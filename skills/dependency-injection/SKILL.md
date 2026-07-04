---
name: dependency-injection
description: >
  Dependency injection patterns for .NET 10. Covers service lifetimes, keyed
  services, the decorator pattern, factory pattern, and common DI pitfalls.
  Load this skill when registering services, resolving lifetime issues, designing
  service composition, or when the user mentions "DI", "dependency injection",
  "service registration", "AddScoped", "AddTransient", "AddSingleton", "keyed
  services", "decorator", "Scrutor", "IServiceCollection", or "captive dependency".
---

# Dependency Injection

## Core Principles

1. **Constructor injection is the default** — Inject dependencies through the constructor (primary constructors make this clean). No service locator, no property injection.
2. **Register explicitly, never by scanning** — On the AOT stack write each `services.AddScoped<IFoo, Foo>()` by hand. Scrutor-style assembly scanning is reflection-based and AOT-hostile — the trimmer strips the scan and registrations silently vanish. A dozen explicit lines are trim-safe and greppable.
3. **A Singleton must never consume a Scoped service** — This is the most common DI bug and the host throws at startup when scope validation is on. A `BackgroundService` is a Singleton; to use scoped services (repositories, `UnitOfWork`) it injects `IServiceScopeFactory` and creates a scope per unit of work.
4. **Register interfaces, resolve interfaces** — Register `services.AddScoped<IOrderRepository, OrderRepository>()`, not the concrete type.
5. **Keyed services for strategy pattern** — .NET 8+ keyed services replace manual factory patterns for selecting between implementations.

## Patterns

### Keyed Services (.NET 8+)

Use keyed services to register and resolve multiple implementations of the same interface.

```csharp
// Registration
builder.Services.AddKeyedScoped<INotificationService, EmailNotificationService>("email");
builder.Services.AddKeyedScoped<INotificationService, SmsNotificationService>("sms");
builder.Services.AddKeyedScoped<INotificationService, PushNotificationService>("push");

// Resolution via attribute
public class OrderHandler([FromKeyedServices("email")] INotificationService notifier)
{
    public async Task Handle(CreateOrder.Command command, CancellationToken ct)
    {
        // ... create order
        await notifier.SendAsync(notification, ct);
    }
}

// Resolution via IServiceProvider
public class NotificationRouter(IServiceProvider provider)
{
    public INotificationService GetService(string channel)
    {
        return provider.GetRequiredKeyedService<INotificationService>(channel);
    }
}
```

### Decorator Pattern

```csharp
// Base service
public interface IOrderService
{
    Task<Result<Order>> CreateAsync(CreateOrderRequest request, CancellationToken ct);
}

public class OrderService(IOrderRepository orders, IUnitOfWork uow, TimeProvider clock) : IOrderService
{
    public async Task<Result<Order>> CreateAsync(CreateOrderRequest request, CancellationToken ct)
    {
        var order = Order.Place(request.CustomerId, clock.GetUtcNow());
        await orders.AddAsync(order, ct);
        await uow.SaveChangesAsync(ct);
        return order;
    }
}

// Decorator — adds logging
public class LoggingOrderService(IOrderService inner, ILogger<LoggingOrderService> logger) : IOrderService
{
    public async Task<Result<Order>> CreateAsync(CreateOrderRequest request, CancellationToken ct)
    {
        logger.LogInformation("Creating order for customer {CustomerId}", request.CustomerId);
        var result = await inner.CreateAsync(request, ct);
        if (result.IsSuccess)
            logger.LogInformation("Order {OrderId} created", result.Value.Id);
        return result;
    }
}

// Registration — manual decoration via a factory (AOT-safe; Scrutor's .Decorate() uses reflection)
builder.Services.AddScoped<OrderService>();
builder.Services.AddScoped<IOrderService>(sp =>
    new LoggingOrderService(sp.GetRequiredService<OrderService>(), sp.GetRequiredService<ILogger<LoggingOrderService>>()));
```

### Explicit Registration via a Feature Extension

There is no convention-based auto-registration on the AOT stack — Scrutor's `Scan(...)` walks assemblies with reflection, which the trimmer removes. Group registrations in a per-layer/per-feature extension method so `Program.cs` stays thin and every binding is visible to the trimmer.

```csharp
// Infrastructure/DependencyInjection.cs — one explicit line per service
public static IServiceCollection AddInfrastructure(this IServiceCollection services, IConfiguration config)
{
    var connectionString = config.GetConnectionString("Sql")!;
    services.AddSingleton(new ConnectionFactory(connectionString));
    services.AddScoped<IUnitOfWork>(_ => new UnitOfWork(connectionString));
    services.AddScoped<IOrderRepository, OrderRepository>();
    services.AddScoped<IOutboxRepository, OutboxRepository>();
    services.AddHostedService<OutboxRelay>();          // Singleton background publisher
    return services;
}

// Program.cs
builder.Services.AddInfrastructure(builder.Configuration);
```

### Factory Pattern

When you need runtime logic to select an implementation.

```csharp
// Register the concrete types explicitly, then select — no ActivatorUtilities (reflection, AOT-hostile)
builder.Services.AddScoped<StripeProcessor>();
builder.Services.AddScoped<PayPalProcessor>();
builder.Services.AddScoped<IPaymentProcessor>(sp =>
{
    var config = sp.GetRequiredService<IOptions<PaymentOptions>>().Value;
    return config.Provider switch
    {
        "stripe" => sp.GetRequiredService<StripeProcessor>(),
        "paypal" => sp.GetRequiredService<PayPalProcessor>(),
        _ => throw new InvalidOperationException($"Unknown payment provider: {config.Provider}")
    };
});
```

### Options Registration

```csharp
// Bind configuration section to a strongly-typed options class
builder.Services.AddOptions<JwtOptions>()
    .BindConfiguration("Jwt")
    .ValidateDataAnnotations()
    .ValidateOnStart();

// Inject as IOptions<T>
public class TokenService(IOptions<JwtOptions> options)
{
    private readonly JwtOptions _jwt = options.Value;
}
```

## Anti-patterns

### A Singleton / BackgroundService Consuming a Scoped Service

```csharp
// BAD — a BackgroundService is a Singleton; the scoped UnitOfWork/repository can't be constructor-injected.
// With scope validation on, the host throws at startup; without it, you leak a captive scope and stale data.
public sealed class OutboxRelay(IUnitOfWork uow, IOutboxRepository outbox) : BackgroundService { }

// GOOD — inject IServiceScopeFactory and create a scope per unit of work
public sealed class OutboxRelay(IServiceScopeFactory scopes) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            using var scope = scopes.CreateScope();
            var outbox = scope.ServiceProvider.GetRequiredService<IOutboxRepository>();
            // ... one batch of work inside this scope, then it disposes ...
            await Task.Delay(TimeSpan.FromSeconds(1), ct);
        }
    }
}
```

### Don't Register Everything as Singleton

```csharp
// BAD — making a service singleton when it depends on scoped state (repository / UnitOfWork)
builder.Services.AddSingleton<OrderService>();

// GOOD — match the lifetime to the service's needs
builder.Services.AddScoped<OrderService>();
```

## Decision Guide

| Scenario | Recommendation |
|----------|---------------|
| Stateless service | Scoped (default) or Transient |
| Configuration / cache | Singleton |
| Repository / `UnitOfWork` | Scoped |
| Scoped service needed inside a Singleton/BackgroundService | Inject `IServiceScopeFactory`, scope per unit of work |
| Multiple implementations | Keyed services (strategy pattern) |
| Cross-cutting behavior | Manual decorator via factory (no Scrutor) |
| Grouping registrations | Explicit `AddXxx()` extension method (no assembly scanning) |
| Runtime implementation selection | Factory delegate over explicitly-registered types |
| Strongly-typed config | `AddOptions<T>().BindConfiguration()` |
