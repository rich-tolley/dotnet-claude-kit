# Common Infrastructure

> Copy-paste implementations for infrastructure types that skills reference. Add these to your `Shared` or `Common` project and register them in `Program.cs`.

## Result Pattern

```csharp
// Result.cs
public class Result
{
    public bool IsSuccess { get; }
    public bool IsFailure => !IsSuccess;
    public List<string> Errors { get; }

    protected Result(bool isSuccess, List<string>? errors = null)
    {
        IsSuccess = isSuccess;
        Errors = errors ?? [];
    }

    public static Result Success() => new(true);
    public static Result Failure(params string[] errors) => new(false, [..errors]);
    public static Result<T> Success<T>(T value) => new(value);
    public static Result<T> Failure<T>(params string[] errors) => new(errors);
}

public class Result<T> : Result
{
    public T Value { get; }

    internal Result(T value) : base(true) => Value = value;
    internal Result(IEnumerable<string> errors) : base(false, [..errors]) => Value = default!;
}
```

## Result to ProblemDetails Extension

```csharp
// ResultExtensions.cs
public static class ResultExtensions
{
    public static IResult ToProblemDetails(this Result result, int statusCode = 400)
    {
        return TypedResults.Problem(
            title: "One or more errors occurred",
            statusCode: statusCode,
            extensions: new Dictionary<string, object?>
            {
                ["errors"] = result.Errors
            });
    }
}
```

## Validation Endpoint Filter

Generic FluentValidation filter for minimal API endpoints.

```csharp
// ValidationFilter.cs
public sealed class ValidationFilter<TRequest> : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context,
        EndpointFilterDelegate next)
    {
        var validator = context.HttpContext.RequestServices.GetService<IValidator<TRequest>>();
        if (validator is null)
            return await next(context);

        var request = context.Arguments.OfType<TRequest>().FirstOrDefault();
        if (request is null)
            return await next(context);

        var validationResult = await validator.ValidateAsync(request);
        if (!validationResult.IsValid)
        {
            return TypedResults.ValidationProblem(validationResult.ToDictionary());
        }

        return await next(context);
    }
}

// Usage on an endpoint
group.MapPost("/", CreateOrder)
    .AddEndpointFilter<ValidationFilter<CreateOrderRequest>>();
```

## Global Exception Handler

Modern `IExceptionHandler` implementation (preferred over inline `UseExceptionHandler` lambda).

```csharp
// GlobalExceptionHandler.cs
public sealed class GlobalExceptionHandler(
    ILogger<GlobalExceptionHandler> logger,
    IHostEnvironment env) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext context,
        Exception exception,
        CancellationToken ct)
    {
        logger.LogError(exception, "Unhandled exception for {Method} {Path}",
            context.Request.Method, context.Request.Path);

        var problem = new ProblemDetails
        {
            Title = "An unexpected error occurred",
            Status = StatusCodes.Status500InternalServerError,
            Type = "https://tools.ietf.org/html/rfc9110#section-15.6.1"
        };

        if (env.IsDevelopment())
        {
            problem.Detail = exception.Message;
        }

        context.Response.StatusCode = problem.Status.Value;
        await context.Response.WriteAsJsonAsync(problem, ct);
        return true;
    }
}
```

## IEndpointRegistrar (Explicit — No Reflection)

Native AOT forbids `Assembly.GetTypes()` scanning and `Activator.CreateInstance`, so there is **no auto-discovery**. Each endpoint group implements `IEndpointRegistrar`, is registered explicitly in DI, and `Program.cs` loops the registrations in deterministic order.

```csharp
// IEndpointRegistrar.cs
public interface IEndpointRegistrar
{
    void Register(IEndpointRouteBuilder app);
}

// Program.cs — explicit registration, then a loop (no scanning)
builder.Services.AddSingleton<IEndpointRegistrar, OrderEndpoints>();
// ...register each group explicitly...

var app = builder.Build();

foreach (var registrar in app.Services.GetServices<IEndpointRegistrar>())
    registrar.Register(app);

// Per-feature endpoint group — registered explicitly above
public sealed class OrderEndpoints : IEndpointRegistrar
{
    public void Register(IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/orders").WithTags("Orders").RequireAuthorization();
        group.MapGet("/", ListOrders);
        group.MapPost("/", CreateOrder).AddEndpointFilter<ValidationFilter<CreateOrderRequest>>();
    }
}
```

## Pagination

```csharp
// PaginationQuery.cs
public sealed record PaginationQuery(int Page = 1, int PageSize = 20)
{
    public int Skip => (Page - 1) * PageSize;
}

// PagedList.cs
public sealed record PagedList<T>(
    List<T> Items,
    int TotalCount,
    int Page,
    int PageSize)
{
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
    public bool HasPrevious => Page > 1;
    public bool HasNext => Page < TotalPages;

    public static async Task<PagedList<T>> CreateAsync(
        IQueryable<T> query, PaginationQuery pagination, CancellationToken ct)
    {
        var totalCount = await query.CountAsync(ct);
        var items = await query
            .Skip(pagination.Skip)
            .Take(pagination.PageSize)
            .ToListAsync(ct);

        return new PagedList<T>(items, totalCount, pagination.Page, pagination.PageSize);
    }
}
```

## Quick Setup Checklist

Register everything in `Program.cs`:

```csharp
// Services
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddSingleton<IValidator<CreateOrderRequest>, CreateOrderRequestValidator>();
builder.Services.AddSingleton<IEndpointRegistrar, OrderEndpoints>();

// Middleware (order matters) — service runs HTTP-only behind TLS-terminating ingress
app.UseExceptionHandler();

// Endpoints — explicit loop, no assembly scanning
foreach (var registrar in app.Services.GetServices<IEndpointRegistrar>())
    registrar.Register(app);
```

Register validators and endpoint registrars explicitly (no `AddValidatorsFromAssemblyContaining` / assembly scanning under AOT). Required NuGet packages:

```bash
dotnet add package FluentValidation
```
