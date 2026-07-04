---
name: minimal-api
description: >
  .NET 10 minimal APIs — the default for building HTTP endpoints. Covers MapGroup,
  endpoint filters, TypedResults, OpenAPI metadata, parameter binding, and route
  conventions.
  Load this skill when creating API endpoints, configuring routing, setting up
  OpenAPI documentation, or when the user mentions "endpoint", "MapGet", "MapPost",
  "MapGroup", "TypedResults", "route", "minimal API", "OpenAPI", "swagger",
  "rate limiting", or "output caching".
---

# Minimal APIs (.NET 10)

## Core Principles

1. **Minimal APIs are the default** — Use controllers only when migrating legacy code. Minimal APIs are lighter, faster, AOT-compatible, and compose cleanly with the reference stack.
2. **Group endpoints with `MapGroup`** — Never scatter individual `MapGet`/`MapPost` calls in `Program.cs`. Group related endpoints together in one file per resource.
3. **Use `TypedResults` for OpenAPI** — `TypedResults.Ok(value)` gives you compile-time type safety AND correct OpenAPI documentation. `Results.Ok(value)` does not.
4. **Wire endpoints explicitly, never by scanning** — `PublishAot=true` forbids reflection-based discovery. Register each group in DI and loop the registrations. Metadata (`.WithName()`, `.WithTags()`, `.WithSummary()`) feeds the OpenAPI spec.

## Patterns

### Explicit Endpoint Registration (Required Pattern)

Every endpoint group lives in its own file and implements `IEndpointRegistrar`. Groups are registered explicitly in DI and `Program.cs` loops the registrations in deterministic order. **No assembly scanning, no `Activator.CreateInstance`, no `app.MapEndpoints()`** — all break trimming/AOT.

```csharp
// Extensions/IEndpointRegistrar.cs
public interface IEndpointRegistrar
{
    void Register(IEndpointRouteBuilder app);
}
```

```csharp
// Program.cs — register each group explicitly, then loop
builder.Services.AddSingleton<IEndpointRegistrar, OrderEndpoints>();
builder.Services.AddSingleton<IEndpointRegistrar, ProductEndpoints>();

var app = builder.Build();

foreach (var registrar in app.Services.GetServices<IEndpointRegistrar>())
    registrar.Register(app);

app.Run();
```

Why explicit over auto-discovery: the older `IEndpointGroup` + `typeof(Program).Assembly.GetTypes()` + `Activator.CreateInstance` pattern relies on runtime reflection, which the AOT trimmer removes — the app compiles but registers zero endpoints at runtime. Explicit registration is a few lines per feature and fully trim-safe.

```csharp
// Features/Orders/OrderEndpoints.cs — one file per endpoint group
public sealed class OrderEndpoints : IEndpointRegistrar
{
    public void Register(IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/v1/orders").WithTags("Orders").RequireAuthorization();

        group.MapPost("/", CreateOrder)
            .WithName("CreateOrder")
            .WithSummary("Create a new order")
            .Produces<Guid>(StatusCodes.Status201Created)
            .ProducesProblem(StatusCodes.Status400BadRequest);

        group.MapGet("/{id:guid}", GetOrder)
            .WithName("GetOrder")
            .Produces<OrderResponse>()
            .ProducesProblem(StatusCodes.Status404NotFound);
    }

    private static async Task<Results<Created<Guid>, ProblemHttpResult>> CreateOrder(
        CreateOrderCommand command, IMediator mediator, CancellationToken ct)
    {
        var result = await mediator.Send(command, ct);
        return result.IsSuccess
            ? TypedResults.Created($"/api/v1/orders/{result.Value}", result.Value)
            : result.Error.ToProblem();   // Error.Code → HTTP status
    }

    private static async Task<Results<Ok<OrderResponse>, ProblemHttpResult>> GetOrder(
        Guid id, IMediator mediator, CancellationToken ct)
    {
        var result = await mediator.Send(new GetOrderQuery(id), ct);
        return result.IsSuccess ? TypedResults.Ok(result.Value) : result.Error.ToProblem();
    }
}
```

### TypedResults for Type-Safe Responses

`TypedResults` provides compile-time guarantees and automatic OpenAPI schema generation.

```csharp
// GOOD — TypedResults with union return type; delegate to a query handler
private static async Task<Results<Ok<ProductDto>, NotFound>> GetProduct(
    Guid id, IMediator mediator, CancellationToken ct)
{
    var result = await mediator.Send(new GetProductQuery(id), ct);
    return result.IsSuccess ? TypedResults.Ok(result.Value) : TypedResults.NotFound();
}
```

### Parameter Binding

.NET 10 minimal APIs bind parameters from route, query, header, body, and DI automatically.

```csharp
// Route parameters
app.MapGet("/orders/{id:guid}", (Guid id) => ...);

// Query parameters (nullable = optional)
app.MapGet("/orders", (int page, int? pageSize, string? status) => ...);

// Complex query parameters with [AsParameters]
public record ListOrdersQuery(int Page = 1, int PageSize = 20, string? Status = null);
app.MapGet("/orders", ([AsParameters] ListOrdersQuery query) => ...);

// Header binding
app.MapGet("/orders", ([FromHeader(Name = "X-Correlation-Id")] string? correlationId) => ...);

// DI services are auto-resolved (no attribute needed)
app.MapPost("/orders", (CreateOrderCommand command, IMediator mediator) => ...);
```

### Endpoint Filters

Filters are the minimal API equivalent of action filters. Use them for cross-cutting concerns.

```csharp
// Validation filter
public class ValidationFilter<TRequest>(IValidator<TRequest> validator) : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var request = context.Arguments.OfType<TRequest>().FirstOrDefault();
        if (request is null)
            return TypedResults.BadRequest("Request body is required.");

        var validationResult = await validator.ValidateAsync(request);
        if (!validationResult.IsValid)
            return TypedResults.ValidationProblem(validationResult.ToDictionary());

        return await next(context);
    }
}

// Apply to an endpoint
group.MapPost("/", CreateOrder)
    .AddEndpointFilter<ValidationFilter<CreateOrderRequest>>();

// Apply to a group (affects all endpoints in the group)
group.AddEndpointFilter<LoggingFilter>();
```

### OpenAPI / Swagger Configuration

.NET 10 has built-in OpenAPI support. Use it instead of Swashbuckle.

```csharp
// Program.cs — service registration only, no endpoint wiring
builder.Services.AddOpenApi();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}
foreach (var registrar in app.Services.GetServices<IEndpointRegistrar>())
    registrar.Register(app);

// Endpoint metadata enriches the OpenAPI spec
group.MapPost("/", CreateOrder)
    .WithName("CreateOrder")
    .WithSummary("Create a new order")
    .WithDescription("Creates a new order for the specified customer with the given line items.")
    .Produces<OrderResponse>(StatusCodes.Status201Created)
    .ProducesValidationProblem()
    .ProducesProblem(StatusCodes.Status500InternalServerError);
```

### Rate Limiting

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("api", opt =>
    {
        opt.PermitLimit = 100;
        opt.Window = TimeSpan.FromMinutes(1);
    });
});

// Apply inside an IEndpointRegistrar.Register method
var group = app.MapGroup("/api/orders")
    .WithTags("Orders")
    .RequireRateLimiting("api");
```

### Output Caching

```csharp
builder.Services.AddOutputCache(options =>
{
    options.AddBasePolicy(builder => builder.Expire(TimeSpan.FromMinutes(5)));
    options.AddPolicy("ByIdCache", builder => builder
        .Expire(TimeSpan.FromMinutes(10))
        .SetVaryByRouteValue("id"));
});

group.MapGet("/{id:guid}", GetOrder)
    .CacheOutput("ByIdCache");
```

## Anti-patterns

### Don't Scan Assemblies or Wire Endpoints in Program.cs

```csharp
// BAD — reflection-based auto-discovery; the AOT trimmer strips the scan, zero endpoints register
app.MapEndpoints();  // typeof(Program).Assembly.GetTypes() + Activator.CreateInstance under the hood

// ALSO BAD — endpoints scattered / manually wired in Program.cs (grows with every feature)
app.MapGet("/orders", GetOrders);
app.MapGroup("/api/products").MapProductEndpoints();

// GOOD — explicit IEndpointRegistrar registration + loop; trim-safe, deterministic
builder.Services.AddSingleton<IEndpointRegistrar, OrderEndpoints>();
foreach (var r in app.Services.GetServices<IEndpointRegistrar>()) r.Register(app);
```

### Don't Use Untyped Results

```csharp
// BAD — Results.Ok doesn't contribute to OpenAPI schema
private static async Task<IResult> GetOrder(Guid id, IMediator mediator, CancellationToken ct)
{
    var result = await mediator.Send(new GetOrderQuery(id), ct);
    return result.IsSuccess ? Results.Ok(result.Value) : Results.NotFound();
}

// GOOD — TypedResults with explicit union type
private static async Task<Results<Ok<OrderResponse>, NotFound>> GetOrder(Guid id, IMediator mediator, CancellationToken ct)
{
    var result = await mediator.Send(new GetOrderQuery(id), ct);
    return result.IsSuccess ? TypedResults.Ok(result.Value) : TypedResults.NotFound();
}
```

### Don't Return Domain Entities Directly

```csharp
// BAD — leaks internal aggregate structure, can't evolve independently, drags Domain types into JSON
private static async Task<Ok<Order>> GetOrder(Guid id, IMediator mediator, CancellationToken ct) =>
    TypedResults.Ok((await mediator.Send(new GetOrderQuery(id), ct)).Value);  // returns the aggregate

// GOOD — the query handler already projects to a DTO; the endpoint just returns it
private static async Task<Results<Ok<OrderResponse>, NotFound>> GetOrder(Guid id, IMediator mediator, CancellationToken ct)
{
    var result = await mediator.Send(new GetOrderQuery(id), ct);
    return result.IsSuccess ? TypedResults.Ok(result.Value) : TypedResults.NotFound();
}
```

## Decision Guide

| Scenario | Recommendation |
|----------|---------------|
| New HTTP API | `IEndpointRegistrar` per feature + explicit DI registration + Program.cs loop |
| Existing MVC project | Keep controllers, migrate incrementally |
| OpenAPI documentation | Use `TypedResults` + `.WithName()` + `.WithSummary()` |
| Request validation | Endpoint filter with FluentValidation |
| Authentication/authorization | `.RequireAuthorization("PolicyName")` on group or endpoint |
| Rate limiting | `AddRateLimiter` + `.RequireRateLimiting()` |
| Response caching | `AddOutputCache` + `.CacheOutput()` |
| Complex model binding | `[AsParameters]` with a record type |
