---
name: clean-architecture
description: >
  The kit's flagship reference architecture: Native-AOT Clean Architecture for
  .NET 10. Covers the 4-project layout (Domain, Application, Infrastructure, Api),
  dependency inversion, CQRS handlers via source-generated Mediator, the Result
  pattern, ADO.NET/stored-procedure repositories behind a scoped UnitOfWork,
  explicit IEndpointRegistrar wiring, and source-generated JSON.
  Load this skill when building a project with Clean Architecture, discussing
  layered architecture, dependency inversion, use cases, AOT layering, or when the
  architecture-advisor recommends Clean Architecture. Load architecture-advisor first.
---

# Clean Architecture (Native AOT)

## Core Principles

1. **Dependency inversion is the foundation** — All dependencies point inward. Domain has zero project references and **zero NuGet packages**. Application references only Domain. Infrastructure references Application and Domain. Api references all but depends on abstractions. The compiler enforces this via project references, not convention.
2. **AOT is the constraint every layer obeys** — `PublishAot=true` on the API means **zero runtime reflection** end-to-end. That single rule eliminates EF Core, Dapper, MediatR, Newtonsoft.Json, and reflection-based DI/routing, and mandates source generation for mediation, JSON, and endpoint wiring.
3. **Domain owns the rules** — Business logic lives in the Domain layer as aggregate methods, value objects, and domain services. The Domain layer knows nothing of databases, HTTP, SQL, or any framework — only pure C# and .NET primitives.
4. **Use cases are the unit of work** — Each command or query is a single handler class in Application. It orchestrates domain objects, persists through repository interfaces, and returns a `Result<T>`. No "service" classes with 20 methods.
5. **Errors are values, not exceptions** — Expected failures (not found, validation, conflict) return `Result<T>`; exceptions are reserved for the genuinely unexpected and caught once at the boundary. Explicit control flow, cheap, and greppable error codes.

## Patterns

### Project Layout

```
src/
  MyApp.Domain/                      # No NuGet packages, no framework refs
    Orders/
      Order.cs                       # Aggregate root with behavior
      OrderLine.cs
      OrderStatus.cs
      IOrderRepository.cs            # Repository INTERFACE lives in Domain
    Common/
      AggregateRoot.cs               # Base: raises domain events
      Result.cs                      # Result / Result<T> + Error
  MyApp.Application/
    Abstractions/
      IUnitOfWork.cs                 # SaveChangesAsync over the shared transaction
      IOutboxRepository.cs           # Writes integration-event rows
      IApplicationJsonSerializer.cs  # Source-gen JSON facade
    Orders/
      Commands/
        CreateOrder/
          CreateOrderCommand.cs
          CreateOrderHandler.cs
      Queries/
        GetOrder/
          GetOrderQuery.cs
          GetOrderHandler.cs
          OrderDto.cs
  MyApp.Infrastructure/
    Persistence/
      ConnectionFactory.cs           # Opens read-only SqlConnections for queries
      UnitOfWork.cs                  # Owns SqlConnection + SqlTransaction (scoped)
      OrderRepository.cs             # ADO.NET, stored procs, Order.Rehydrate(...)
      OutboxRepository.cs
    DependencyInjection.cs           # AddInfrastructure extension
  MyApp.Api/
    Endpoints/OrderEndpoints.cs      # Implements IEndpointRegistrar
    Serialization/ApiJsonContext.cs  # [JsonSerializable] for HTTP types
    Program.cs                       # CreateSlimBuilder + registrar loop
```

Layers at the project level; features (`Orders/Commands/`, `Orders/Queries/`) within Application.

### AOT Project Setup

Every project is AOT-clean; the API is AOT-published.

```xml
<!-- all projects (Directory.Build.props) -->
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
  <LangVersion>preview</LangVersion>          <!-- C# 14 -->
  <Nullable>enable</Nullable>
  <IsTrimmable>true</IsTrimmable>
  <IsAotCompatible>true</IsAotCompatible>
</PropertyGroup>

<!-- API project only -->
<PropertyGroup>
  <PublishAot>true</PublishAot>
  <EnableTrimAnalyzer>true</EnableTrimAnalyzer>
  <EnableAotAnalyzer>true</EnableAotAnalyzer>
</PropertyGroup>
```

`Program.cs` uses `WebApplication.CreateSlimBuilder(args)` (not `CreateBuilder`) — it wires no Kestrel HTTPS, so keep the service HTTP-only behind TLS-terminating ingress and never advertise an `https://` URL in `launchSettings.json`.

### Repository Interfaces in Domain, ADO.NET in Infrastructure

The repository interface belongs to Domain; the ADO.NET implementation is an Infrastructure plugin. Command repositories share the scoped `UnitOfWork`'s connection and transaction so the aggregate write and the outbox row commit atomically.

```csharp
// Domain/Orders/IOrderRepository.cs — Domain owns the contract
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(OrderId id, CancellationToken ct);
    Task AddAsync(Order order, CancellationToken ct);
}

// Application/Abstractions/IUnitOfWork.cs
public interface IUnitOfWork
{
    SqlConnection Connection { get; }
    SqlTransaction Transaction { get; }
    Task<int> SaveChangesAsync(CancellationToken ct);   // commits the transaction
}

// Infrastructure/Persistence/OrderRepository.cs — every call is a stored procedure
internal sealed class OrderRepository(IUnitOfWork uow) : IOrderRepository
{
    public async Task<Order?> GetByIdAsync(OrderId id, CancellationToken ct)
    {
        await using var cmd = new SqlCommand("dbo.Order_GetById", uow.Connection, uow.Transaction)
            { CommandType = CommandType.StoredProcedure };
        cmd.Parameters.AddWithValue("@Id", id.Value);

        await using var reader = await cmd.ExecuteReaderAsync(ct);
        if (!await reader.ReadAsync(ct)) return null;

        // Rehydrate a known-valid row by column index — no events, no rules
        return Order.Rehydrate(new OrderId(reader.GetGuid(0)), new CustomerId(reader.GetGuid(1)),
            (OrderStatus)reader.GetInt32(2), reader.GetDateTimeOffset(3));
    }

    public async Task AddAsync(Order order, CancellationToken ct)
    {
        // Uses uow.Transaction — commits atomically with the outbox row on SaveChangesAsync
        await using var cmd = new SqlCommand("dbo.Order_Insert", uow.Connection, uow.Transaction)
            { CommandType = CommandType.StoredProcedure };
        cmd.Parameters.AddWithValue("@Id", order.Id.Value);
        cmd.Parameters.AddWithValue("@CustomerId", order.CustomerId.Value);
        await cmd.ExecuteNonQueryAsync(ct);
    }
}
```

Why interfaces-in-Domain + ADO.NET: EF Core's AOT support is incomplete and Dapper maps by reflection — both break under `PublishAot`. Stored procedures named `{Entity}_{Verb}` keep SQL out of the binary; `Rehydrate()` reconstructs an already-valid row, so it runs no invariant checks.

### Use Case Handler (Command) via Source-Generated Mediator

Use `Mediator` by martinothamar (`Mediator.Abstractions` + `Mediator.SourceGenerator`), not MediatR — the generator builds a static dispatch table at compile time, no reflection.

```csharp
// Application/Orders/Commands/CreateOrder/CreateOrderCommand.cs
public sealed record CreateOrderCommand(Guid CustomerId, IReadOnlyList<OrderLineDto> Lines)
    : ICommand<Result<Guid>>;

public sealed record OrderLineDto(Guid ProductId, int Quantity, decimal UnitPrice);

// Application/Orders/Commands/CreateOrder/CreateOrderHandler.cs
internal sealed class CreateOrderHandler(
    IOrderRepository orders,
    IOutboxRepository outbox,
    IUnitOfWork uow,
    TimeProvider clock) : ICommandHandler<CreateOrderCommand, Result<Guid>>
{
    public async ValueTask<Result<Guid>> Handle(CreateOrderCommand command, CancellationToken ct)
    {
        var order = Order.Place(new CustomerId(command.CustomerId), clock.GetUtcNow());

        foreach (var line in command.Lines)
            if (order.AddLine(new ProductId(line.ProductId), line.Quantity, new Money(line.UnitPrice, "USD")) is { IsFailure: true } f)
                return f.Error;   // Result short-circuits, no exception

        await orders.AddAsync(order, ct);

        // Write the integration event to the outbox in the SAME transaction — never dual-write
        foreach (var evt in order.DomainEvents)
            await outbox.AddAsync(evt, ct);            // repo owns source-gen JSON serialization

        await uow.SaveChangesAsync(ct);                // commits aggregate + outbox atomically
        return order.Id.Value;
    }
}
```

**Critical placement rule:** `Mediator.SourceGenerator` (an analyzer) goes in the **API project only**. The API references Application, so the generator sees every handler from that one compilation. Adding it to Application too generates a second `AddMediator()` and fails the build with CS0121.

### Use Case Handler (Query)

Query handlers open a read-only connection via `ConnectionFactory` (no `UnitOfWork`, no transaction) and project straight to a DTO — they never load an aggregate.

```csharp
// Application/Orders/Queries/GetOrder/GetOrderHandler.cs
internal sealed class GetOrderHandler(ConnectionFactory factory)
    : IQueryHandler<GetOrderQuery, Result<OrderDto>>
{
    public async ValueTask<Result<OrderDto>> Handle(GetOrderQuery query, CancellationToken ct)
    {
        await using var conn = await factory.OpenAsync(ct);
        await using var cmd = new SqlCommand("dbo.Order_GetSummary", conn)
            { CommandType = CommandType.StoredProcedure };
        cmd.Parameters.AddWithValue("@Id", query.OrderId);

        await using var reader = await cmd.ExecuteReaderAsync(ct);
        return await reader.ReadAsync(ct)
            ? new OrderDto(reader.GetGuid(0), reader.GetGuid(1), reader.GetDecimal(2), reader.GetString(3), reader.GetDateTimeOffset(4))
            : Error.NotFound("Order", query.OrderId);
    }
}
```

### Result Pattern

```csharp
// Domain/Common/Result.cs
public sealed record Error(string Code, string Message)
{
    public static Error NotFound(string resource, object id) => new($"{resource}.NotFound", $"{resource} '{id}' was not found.");
    public static Error Validation(string field, string msg)  => new($"Validation.{field}", msg);
    public static Error Conflict(string message)              => new("Conflict", message);
}
// Result<T> has implicit conversions from T (Success) and Error (Failure).
return Error.Conflict("A product with this SKU already exists.");   // no exception thrown
```

Endpoints map `Error.Code` to HTTP status: `*.NotFound` → 404, `Validation.*` → 400, `Conflict` → 409, everything else → 500 (via one `IExceptionHandler` for the genuinely unexpected).

### Aggregate with Behavior

A `static Create()`/`Place()` factory enforces invariants and raises domain events; a separate `static Rehydrate()` reconstructs a known-valid database row (no events, no rules) for the repository.

```csharp
// Domain/Orders/Order.cs
public sealed class Order : AggregateRoot
{
    private Order() { } // rehydration

    public OrderId Id { get; private set; }
    public CustomerId CustomerId { get; private set; }
    public OrderStatus Status { get; private set; }
    public DateTimeOffset PlacedAt { get; private set; }

    public static Order Place(CustomerId customerId, DateTimeOffset now)   // invariants + events
    {
        var order = new Order { Id = OrderId.New(), CustomerId = customerId, Status = OrderStatus.Placed, PlacedAt = now };
        order.RaiseDomainEvent(new OrderPlaced(order.Id, customerId, now));
        return order;
    }

    public static Order Rehydrate(OrderId id, CustomerId customerId, OrderStatus status, DateTimeOffset placedAt) =>
        new() { Id = id, CustomerId = customerId, Status = status, PlacedAt = placedAt };  // no events

    public Result AddLine(ProductId productId, int quantity, Money unitPrice)
    {
        if (Status is not OrderStatus.Placed) return Error.Conflict("Order is not open for changes.");
        if (quantity <= 0) return Error.Validation(nameof(quantity), "Quantity must be positive.");
        return Result.Success();
    }
}
```

See the **ddd** skill for value objects, strongly-typed IDs, and the `AggregateRoot`/domain-event base.

### Endpoint Wiring — Explicit IEndpointRegistrar

AOT forbids `Assembly.GetTypes()` scanning, so there is no auto-discovery. Each group implements `IEndpointRegistrar`, is registered explicitly, and `Program.cs` loops the registrations. See **minimal-api** for the interface and loop in full.

```csharp
// Api/Endpoints/OrderEndpoints.cs
internal sealed class OrderEndpoints : IEndpointRegistrar
{
    public void Register(IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/v1/orders").WithTags("Orders").RequireAuthorization();
        group.MapPost("/", CreateOrder).WithName("CreateOrder");
    }

    private static async Task<Results<Created<Guid>, ProblemHttpResult>> CreateOrder(
        CreateOrderCommand command, IMediator mediator, CancellationToken ct)
    {
        var result = await mediator.Send(command, ct);
        return result.IsSuccess
            ? TypedResults.Created($"/api/v1/orders/{result.Value}", result.Value)
            : result.Error.ToProblem();   // Error.Code → HTTP status; GET follows the same shape
    }
}
```

### AOT-Safe Serialization

`System.Text.Json` source generation only. Register a `JsonSerializerContext` per boundary: one in Application for integration-event payloads (behind `IApplicationJsonSerializer`, never raw `JsonSerializer.Serialize<T>`), one in the API for HTTP types. A single shared context would force Application to reference the API (circular).

```csharp
// Api/Serialization/ApiJsonContext.cs
[JsonSerializable(typeof(CreateOrderCommand)), JsonSerializable(typeof(OrderDto))]
internal sealed partial class ApiJsonContext : JsonSerializerContext;

// Program.cs — register the context so HTTP (de)serialization uses generated metadata
builder.Services.ConfigureHttpJsonOptions(o =>
    o.SerializerOptions.TypeInfoResolverChain.Insert(0, ApiJsonContext.Default));
```

### Infrastructure DI Registration

No `AddDbContext`/`UseNpgsql`. Register the connection string source, a **scoped** `UnitOfWork` and repositories, and the `ConnectionFactory` for queries.

```csharp
// Infrastructure/DependencyInjection.cs
public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(this IServiceCollection services, IConfiguration config)
    {
        var connectionString = config.GetConnectionString("Sql")!;
        services.AddSingleton(new ConnectionFactory(connectionString));  // opens read-only conns
        services.AddScoped<IUnitOfWork>(_ => new UnitOfWork(connectionString));
        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddScoped<IOutboxRepository, OutboxRepository>();
        return services;
    }
}
```

## Anti-patterns

### Anemic Domain Model

```csharp
// BAD — entity is a data bag, all logic in the handler
public sealed class Order { public OrderStatus Status { get; set; } public List<OrderLine> Lines { get; set; } = []; }
order.Status = OrderStatus.Confirmed;   // no invariant check

// GOOD — aggregate encapsulates its own rules (see Aggregate pattern above)
var order = Order.Place(customerId, clock.GetUtcNow());
```

### EF Core / DbContext on the AOT Path

```csharp
// BAD — Domain or Application references EF Core; AOT support is incomplete, and it couples layers
public sealed class OrderService(AppDbContext db) { }

// GOOD — Domain defines the repository interface, Infrastructure implements it with ADO.NET
public interface IOrderRepository { Task<Order?> GetByIdAsync(OrderId id, CancellationToken ct); }
```

### Reflection-Based Mediation or Endpoint Scanning

```csharp
// BAD — MediatR / assembly scanning; IL2026/IL3050, fails when AOT-published
builder.Services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(asm));
app.MapEndpointsByScanningAssembly();

// GOOD — source-generated dispatch table + explicit registrar registration
builder.Services.AddMediator();                                   // generator in the API project only
builder.Services.AddSingleton<IEndpointRegistrar, OrderEndpoints>();
```

### Shared DbContext Abstraction Instead of Repositories

```csharp
// BAD — a shared IAppDbContext with DbSet<T> re-introduces EF Core, leaks IQueryable, breaks AOT
public interface IAppDbContext { DbSet<Order> Orders { get; } }

// GOOD — each command aggregate gets a repository interface in Domain (ADO.NET impl in Infrastructure);
// queries bypass repositories entirely: ConnectionFactory + stored proc → DTO
public interface IOrderRepository { Task<Order?> GetByIdAsync(OrderId id, CancellationToken ct); }
```

### Dual-Writing State and Events

```csharp
// BAD — DB write and broker send in the same path; the event is lost if the send fails after commit
await orders.AddAsync(order, ct);
await serviceBusSender.SendAsync(evt, ct);

// GOOD — write the event to the outbox in the same transaction; a CDC processor publishes it later
foreach (var evt in order.DomainEvents) await outbox.AddAsync(evt, ct);
await uow.SaveChangesAsync(ct);
```

## Decision Guide

| Scenario | Recommendation |
|----------|---------------|
| New long-lived .NET 10 service | Full AOT Clean Architecture (this skill) |
| Persistence | ADO.NET + stored procedures; repo interfaces in Domain, impls in Infrastructure |
| Command write + integration event | Share the scoped `UnitOfWork`; write outbox row in the same transaction |
| Read query | `ConnectionFactory` → stored proc → DTO; never load an aggregate |
| Mediation | Source-generated `Mediator`; analyzer in the API project only |
| Expected failure (not found/validation/conflict) | `Result<T>` + `Error` factory, mapped to HTTP status |
| Endpoint wiring | Explicit `IEndpointRegistrar` registrations, looped in Program.cs |
| Serialization | Source-generated `JsonSerializerContext` per boundary |
| When to add a Domain layer | Business rules involve invariants across entity groups |
| Thin CRUD / short-lived MVP, no AOT need | Vertical Slice + EF Core (`vertical-slice`) — deliberate exception |

## Related

- `architecture-advisor` — when to take this stack vs the simpler fallback (load first)
- `ddd` — aggregates, value objects, strongly-typed IDs, domain events
- `minimal-api` — `IEndpointRegistrar` interface and Program.cs loop
- `messaging` — source-generated Mediator, transactional outbox, CDC relay
- `dependency-injection` — lifetimes, scoping a Scoped service inside a Singleton
- `error-handling` — Result pattern, ProblemDetails, exception boundary
