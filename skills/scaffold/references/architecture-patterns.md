# Architecture Patterns — /scaffold Reference

Loaded by `/scaffold` Step 4. Shared shapes are stated once below; each
architecture section then gives only its file placement map and the deltas
from the shared shapes. The **default is the reference stack** (Native-AOT
Clean Architecture + DDD + source-gen Mediator + ADO.NET/stored procedures +
`IEndpointRegistrar`). VSA + EF Core is the explicitly-labelled simpler
fallback — use it only when the project took the fallback path.

## Shared Shapes (Reference Stack)

These shapes are identical everywhere on the reference stack — only file
placement and internal detail change per architecture.

### Endpoint Registrar (no reflection)

AOT forbids assembly scanning, so there is **no `IEndpointGroup`
auto-discovery**. Each group implements `IEndpointRegistrar`, is registered
explicitly in DI, and `Program.cs` loops the registrations. Endpoints stay thin
and dispatch through the source-generated Mediator `ISender`; the OpenAPI schema
comes from `TypedResults` union return types:

```csharp
// Api/Endpoints/ProductEndpoints.cs — registered via AddSingleton<IEndpointRegistrar, ProductEndpoints>()
public sealed class ProductEndpoints : IEndpointRegistrar
{
    public void Register(IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/products").WithTags("Products").RequireAuthorization();

        group.MapPost("/", CreateProduct)
            .WithName("CreateProduct").WithSummary("Create a new product")
            .Produces<CreateProductResponse>(StatusCodes.Status201Created)
            .ProducesValidationProblem().ProducesProblem(StatusCodes.Status409Conflict)
            .AddEndpointFilter<ValidationFilter<CreateProductCommand>>();

        group.MapGet("/", ListProducts)
            .WithName("ListProducts").WithSummary("List products with pagination")
            .Produces<PagedList<ProductSummary>>();

        group.MapGet("/{id:guid}", GetProduct)
            .WithName("GetProduct")
            .Produces<ProductDetail>().ProducesProblem(StatusCodes.Status404NotFound);
    }

    private static async Task<IResult> CreateProduct(
        CreateProductCommand cmd, ISender sender, CancellationToken ct)
    {
        var result = await sender.Send(cmd, ct);
        return result.IsSuccess
            ? TypedResults.Created($"/api/products/{result.Value.Id}", result.Value)
            : result.ToProblemDetails();
    }

    private static async Task<Ok<PagedList<ProductSummary>>> ListProducts(
        [AsParameters] PaginationQuery paging, ISender sender, CancellationToken ct)
    {
        var page = await sender.Send(new ListProductsQuery(paging.Page, paging.PageSize), ct);
        return TypedResults.Ok(page.Value);
    }

    private static async Task<Results<Ok<ProductDetail>, NotFound>> GetProduct(
        Guid id, ISender sender, CancellationToken ct)
    {
        var result = await sender.Send(new GetProductQuery(id), ct);
        return result.IsSuccess ? TypedResults.Ok(result.Value) : TypedResults.NotFound();
    }
}

// Program.cs — explicit loop, deterministic order, no scanning
foreach (var registrar in app.Services.GetServices<IEndpointRegistrar>())
    registrar.Register(app);

// Common/PaginationQuery.cs — bounded pagination, shared across features
public record PaginationQuery(int Page = 1, int PageSize = 20)
{
    public int Page { get; init; } = Math.Max(1, Page);
    public int PageSize { get; init; } = Math.Clamp(PageSize, 1, 50);
}
public record PagedList<T>(List<T> Items, int TotalCount, int Page, int PageSize);
```

### Validator

FluentValidation with meaningful rules — ranges, required fields, max lengths.
Never an empty validator:

```csharp
internal sealed class Validator : AbstractValidator<CreateProductCommand>
{
    public Validator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(200);
        RuleFor(x => x.Sku).NotEmpty().MaximumLength(50);
        RuleFor(x => x.Price).GreaterThan(0);
    }
}
```

### Aggregate + Repository (ADO.NET / stored procedures)

Repository **interfaces live in Domain**; ADO.NET implementations live in
Infrastructure. Every query and command calls a stored procedure named
`{Entity}_{Verb}` (`CommandType.StoredProcedure`) — never runtime-built SQL.
`Rehydrate(...)` maps rows by column index. Command repositories share the
scoped `UnitOfWork` (its `SqlConnection`/`SqlTransaction`) so the aggregate write
and its outbox row commit atomically. **No `AppDbContext`, no `db.Products` LINQ.**

```csharp
// Domain/Products/IProductRepository.cs — interface in Domain, no NuGet deps
public interface IProductRepository
{
    ValueTask<bool> SkuExistsAsync(string sku, CancellationToken ct);
    ValueTask AddAsync(Product product, CancellationToken ct);
    ValueTask<Product?> GetByIdAsync(ProductId id, CancellationToken ct);
}

// Infrastructure/Products/ProductRepository.cs — ADO.NET, shares the scoped UnitOfWork
internal sealed class ProductRepository(IUnitOfWork uow) : IProductRepository
{
    public async ValueTask AddAsync(Product product, CancellationToken ct)
    {
        await using var cmd = uow.CreateCommand("dbo.Product_Insert");   // shares connection + tx
        cmd.CommandType = CommandType.StoredProcedure;
        cmd.Parameters.AddWithValue("@Id", product.Id.Value);
        cmd.Parameters.AddWithValue("@Name", product.Name);
        cmd.Parameters.AddWithValue("@Sku", product.Sku.Value);
        cmd.Parameters.AddWithValue("@Price", product.Price);
        await cmd.ExecuteNonQueryAsync(ct);
    }

    public async ValueTask<Product?> GetByIdAsync(ProductId id, CancellationToken ct)
    {
        await using var cmd = uow.CreateCommand("dbo.Product_GetById");
        cmd.CommandType = CommandType.StoredProcedure;
        cmd.Parameters.AddWithValue("@Id", id.Value);
        await using var reader = await cmd.ExecuteReaderAsync(ct);
        return await reader.ReadAsync(ct)
            ? Product.Rehydrate(reader.GetGuid(0), reader.GetString(1), reader.GetString(2), reader.GetDecimal(3))
            : null;
    }
    // SkuExistsAsync omitted for brevity — calls dbo.Product_SkuExists
}
```

> **Fallback stack only (VSA + EF):** instead of a repository + stored procs,
> pair a clean entity with an `IEntityTypeConfiguration<T>` (no data annotations
> on the entity) and run `dotnet ef migrations add AddProduct`.

### Integration Test (WebApplicationFactory over in-memory fakes)

Swap the data-access boundary (`IProductRepository`, `IUnitOfWork`) for
handwritten in-memory fakes that enforce the real contract — the rest of the DI
graph, endpoints, Mediator dispatch, and JSON stay real. No Testcontainers, no
real DB (that is the EF fallback path only). One happy-path and one failure
test per scaffolded operation:

```csharp
// Tests/Fixtures/ApiFactory.cs
public sealed class ApiFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder) =>
        builder.ConfigureServices(services =>
        {
            services.RemoveAll<IProductRepository>();
            services.RemoveAll<IUnitOfWork>();
            services.AddSingleton<InMemoryProductRepository>();
            services.AddSingleton<IProductRepository>(sp => sp.GetRequiredService<InMemoryProductRepository>());
            services.AddSingleton<IUnitOfWork, FakeUnitOfWork>();
        });
}

// Tests/Products/CreateProductTests.cs
public sealed class CreateProductTests(ApiFactory factory) : IClassFixture<ApiFactory>
{
    private readonly HttpClient _client = factory.CreateClient();

    [Fact]
    public async Task CreateProduct_ValidRequest_Returns201()
    {
        // Arrange
        var command = new { Name = "Widget", Sku = "SKU-1", Price = 29.99m };

        // Act
        var response = await _client.PostAsJsonAsync("/api/products", command);

        // Assert
        Assert.Equal(HttpStatusCode.Created, response.StatusCode);
        var result = await response.Content.ReadFromJsonAsync<JsonElement>();
        Assert.NotEqual(Guid.Empty, result.GetProperty("id").GetGuid());
    }

    [Fact]
    public async Task CreateProduct_DuplicateSku_ReturnsConflict()
    {
        var command = new { Name = "Widget", Sku = "SKU-1", Price = 29.99m };
        await _client.PostAsJsonAsync("/api/products", command);
        var response = await _client.PostAsJsonAsync("/api/products", command);
        Assert.Equal(HttpStatusCode.Conflict, response.StatusCode);
    }
}
```

Additionally scaffold the direct DI-graph / hosted-service tests (see the
`testing` skill) — the fake-swapping factory never exercises the real
`BackgroundService`, `IHealthCheck`, or production DI wiring.

## Clean Architecture + DDD (Reference Stack — DEFAULT)

### File Placement

| File | Purpose |
|------|---------|
| `Domain/Products/Product.cs` | Aggregate root — `Create()` raises events, `Rehydrate()` reconstructs |
| `Domain/Products/ProductId.cs`, `Sku.cs` | Strongly-typed ID + value objects (`Create() → Result<T>`) |
| `Domain/Products/IProductRepository.cs` | Repository interface (shared shape) |
| `Application/Products/Commands/CreateProduct.cs` | `ICommand` + handler + validator |
| `Application/Products/Queries/GetProduct.cs` | `IQuery` + handler + DTO |
| `Infrastructure/Products/ProductRepository.cs` | ADO.NET + stored procs (shared shape) |
| `Api/Endpoints/ProductEndpoints.cs` | `IEndpointRegistrar` (shared shape) |
| `Tests/Products/CreateProductTests.cs` | Integration tests over fakes (shared shape) |

### Deltas

- Commands/queries use **source-generated Mediator** (`Mediator.Abstractions` +
  `Mediator.SourceGenerator`, MIT). Messages implement `ICommand<Result<T>>` /
  `IQuery<Result<T>>`; handlers implement `ICommandHandler`/`IQueryHandler` and
  return `ValueTask`. The generator analyzer goes in the **API project only**
  (CS0121 otherwise).
- Handlers depend on **repository interfaces + `IUnitOfWork`**, never a
  `DbContext` or an `IAppDbContext` abstraction.
- Command handlers write the integration-event payload to the outbox in the
  same `UnitOfWork` transaction — never dual-write to a broker.

```csharp
// Application/Products/Commands/CreateProduct.cs
public sealed record CreateProductCommand(string Name, string Sku, decimal Price)
    : ICommand<Result<CreateProductResponse>>;
public sealed record CreateProductResponse(Guid Id);

internal sealed class CreateProductCommandHandler(
    IProductRepository repo, IUnitOfWork uow, IOutboxRepository outbox)
    : ICommandHandler<CreateProductCommand, Result<CreateProductResponse>>
{
    public async ValueTask<Result<CreateProductResponse>> Handle(CreateProductCommand cmd, CancellationToken ct)
    {
        if (await repo.SkuExistsAsync(cmd.Sku, ct))
            return Error.Conflict("A product with this SKU already exists.");

        var product = Product.Create(cmd.Name, cmd.Sku, cmd.Price);   // Result<Product>
        if (product.IsFailure) return product.Error;

        await repo.AddAsync(product.Value, ct);
        await outbox.AddAsync(product.Value.DrainEvents(), ct);
        await uow.SaveChangesAsync(ct);                                // one transaction
        return new CreateProductResponse(product.Value.Id.Value);
    }
}
```

## DDD Building Blocks

The aggregate root is the consistency boundary. A `static Create()` factory
enforces invariants and raises domain events; a separate `static Rehydrate()`
reconstructs a known-valid database row (no events, no rules). Value objects own
their validation and return `Result<T>`.

```csharp
// Domain/Products/Product.cs — aggregate root
public sealed class Product
{
    private readonly List<DomainEvent> _events = [];
    public ProductId Id { get; }
    public string Name { get; private set; }
    public Sku Sku { get; }
    public decimal Price { get; private set; }

    private Product(ProductId id, string name, Sku sku, decimal price) =>
        (Id, Name, Sku, Price) = (id, name, sku, price);

    public static Result<Product> Create(string name, string sku, decimal price)
    {
        var skuResult = Sku.Create(sku);
        if (skuResult.IsFailure) return skuResult.Error;
        if (price <= 0) return Error.Validation(nameof(price), "Price must be positive.");

        var product = new Product(ProductId.New(), name, skuResult.Value, price);
        product._events.Add(new ProductCreated(product.Id, product.Sku));
        return product;
    }

    // No events, no validation — the row was already valid when it was persisted.
    public static Product Rehydrate(Guid id, string name, string sku, decimal price) =>
        new(new ProductId(id), name, Sku.Rehydrate(sku), price);

    public IReadOnlyList<DomainEvent> DrainEvents() { var e = _events.ToList(); _events.Clear(); return e; }
}
```

## Modular Monolith

Keep the modular concept; **each module internally uses the reference stack**
(ADO.NET repositories, source-gen Mediator, `IEndpointRegistrar`, in-memory-fake
tests). Cross-module communication is via integration events / shared contracts
only — never a cross-module project reference.

### File Placement

| File | Purpose |
|------|---------|
| `Modules/{Name}/{Name}Module.cs` | DI registration (repositories, handlers, endpoints) |
| `Modules/{Name}/Domain/*.cs` | Aggregates, value objects, repository interfaces |
| `Modules/{Name}/Application/**` | Commands/queries via source-gen Mediator |
| `Modules/{Name}/Infrastructure/*Repository.cs` | ADO.NET + stored procs, module-owned schema |
| `Modules/{Name}/Endpoints/{Name}Endpoints.cs` | `IEndpointRegistrar` (shared shape) |
| `Tests/Modules/{Name}/*Tests.cs` | Integration tests over fakes (shared shape) |

### Deltas

- Each module owns its schema and its own repositories; no cross-module project
  references. Cross-module comms go through the transactional outbox +
  integration events.
- The module's `Add{Name}Module` registers its repositories, `IUnitOfWork`, and
  its `IEndpointRegistrar` in DI.

```csharp
// Modules/Inventory/InventoryModule.cs — DI only, no inline endpoint wiring
public static class InventoryModule
{
    public static IServiceCollection AddInventoryModule(this IServiceCollection services)
    {
        services.AddScoped<IUnitOfWork, InventoryUnitOfWork>();
        services.AddScoped<IStockRepository, StockRepository>();          // ADO.NET + inventory.* procs
        services.AddSingleton<IEndpointRegistrar, InventoryEndpoints>();
        return services;
    }
}
```

## Vertical Slice Architecture (VSA) — Simpler Fallback

> This is the deliberate simpler fallback (short-lived MVP, thin CRUD, no AOT
> requirement), **not** the kit's reference stack — see `architecture-advisor`.
> It uses EF Core `DbContext`-direct and `IEndpointGroup` auto-discovery.

### File Placement

| File | Purpose |
|------|---------|
| `Features/{Name}/Create{Name}.cs` | Command + handler + validator + response in one file |
| `Features/{Name}/Get{Name}.cs` | Query + handler + response |
| `Features/{Name}/{Name}Endpoints.cs` | Endpoint group (`IEndpointGroup`) |
| `Features/{Name}/{Name}Configuration.cs` | EF configuration |
| `Tests/Features/{Name}/Create{Name}Tests.cs` | Integration tests (Testcontainers, real DB) |

### Delta: Single-File Feature

Everything for one operation lives in a static wrapper class. Handler is plain
(no Mediator), injects `AppDbContext`, and returns `Result<T>`:

```csharp
// Features/Products/CreateProduct.cs
namespace MyApp.Features.Products;

public static class CreateProduct
{
    public record Command(string Name, string Sku, decimal Price);
    public record Response(Guid Id);

    internal sealed class Handler(AppDbContext db, TimeProvider clock)
    {
        public async Task<Result<Response>> HandleAsync(Command command, CancellationToken ct)
        {
            var product = Product.Create(command.Name, command.Sku, command.Price);
            db.Products.Add(product);
            await db.SaveChangesAsync(ct);
            return Result.Success(new Response(product.Id));
        }
    }

    internal sealed class Validator : AbstractValidator<Command> { /* shared validator shape */ }
}
```

## Anti-patterns

### Scaffolding Without Architecture

```csharp
// BAD — generating code without knowing the project's stack
public class CreateProductHandler { /* random structure */ }

// GOOD — default to the reference stack for greenfield; detect existing shape otherwise
public sealed class CreateProductCommandHandler(IProductRepository repo, IUnitOfWork uow)
    : ICommandHandler<CreateProductCommand, Result<CreateProductResponse>> { }
```

### Reflection-Based Endpoint Discovery (breaks AOT)

```csharp
// BAD — IEndpointGroup auto-discovery scans the assembly; IL2026/IL3050 under AOT
app.MapEndpoints();   // reference stack forbids this

// GOOD — explicit IEndpointRegistrar registrations, looped in Program.cs
builder.Services.AddSingleton<IEndpointRegistrar, ProductEndpoints>();
```

### EF Core / `db.Products` LINQ on the Reference Stack

```csharp
// BAD — EF Core AOT support is incomplete; Dapper maps by reflection
var product = await db.Products.FirstOrDefaultAsync(p => p.Id == id, ct);

// GOOD — ADO.NET calling a stored procedure, Rehydrate maps by column index
await using var cmd = uow.CreateCommand("dbo.Product_GetById");
cmd.CommandType = CommandType.StoredProcedure;
```

### Feature Without Tests

Always scaffold feature + test as a single unit. `CreateProduct.cs` +
`CreateProductTests.cs` are never generated separately.

### Anemic DTOs That Mirror Entities 1:1

```csharp
// BAD — DTO mirrors entity with no purpose
public record ProductDto(Guid Id, string Name, string Sku, decimal Price, bool IsActive, DateTime CreatedAt, DateTime? UpdatedAt);

// GOOD — response shaped for the consumer
public record ProductSummary(Guid Id, string Name, decimal Price);
```

## Decision Guide

| Scenario | Architecture | Scaffold Pattern |
|----------|-------------|-----------------|
| New long-lived service / greenfield feature | CA + DDD (reference stack) | Aggregate + repository/stored-proc + source-gen Mediator handler + `IEndpointRegistrar` |
| Complex domain logic | CA + DDD | Aggregate method + thin Application handler + domain event |
| Feature in a module | Modular Monolith | Feature in `Modules/{Name}` using the reference stack + integration events |
| New aggregate | Reference stack | Aggregate (`Create`/`Rehydrate`) + repository interface + stored procs |
| New module | Modular Monolith | Module folder + repositories + DI registration + integration events |
| Thin CRUD / short-lived MVP, no AOT need | VSA (fallback) | Single-file feature (Command + Handler + Validator + Response) + EF config |
| Architecture unknown (existing codebase) | Any | **Ask first** — run architecture-advisor questionnaire |
