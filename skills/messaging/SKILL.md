---
name: messaging
description: >
  Messaging and CQRS dispatch for the AOT reference stack. Covers source-generated
  Mediator (martinothamar) for in-process commands/queries and pipeline behaviours,
  the ADO.NET/stored-procedure transactional outbox, a CDC relay that publishes to
  the broker, integration-event contracts, and idempotent consumers.
  Load this skill when implementing CQRS dispatch, event-driven communication,
  background publishing, module-to-module messaging, or when the user mentions
  "Mediator", "ICommand", "IQuery", "pipeline behaviour", "outbox", "CDC",
  "integration event", "Service Bus", "publish", "consumer", "saga", or "pub/sub".
---

# Messaging

## Core Principles

1. **Source-generated `Mediator` is the default dispatcher** — Use `Mediator` by martinothamar (`Mediator.Abstractions` + `Mediator.SourceGenerator`). It builds a static dispatch table at compile time — no reflection — so it survives `PublishAot=true`. MediatR (reflection, IL2026/IL3050) and Wolverine/MassTransit (reflection-based discovery) are **not AOT-compatible** and are fallbacks only for non-AOT services.
2. **Transactional outbox for reliability** — A state change and its integration event commit in **one SQL transaction** via an outbox table. Never publish to the broker in the same code path as the database write — a dual-write loses or phantoms events on partial failure.
3. **A CDC relay publishes, the handler never does** — A `BackgroundService` reads new outbox rows via SQL Server Change Data Capture (checkpointed by LSN) and publishes to the broker behind a Polly pipeline. Delivery is at-least-once; broker dedup + idempotent consumers cover re-delivery.
4. **Messages are contracts** — Integration events are simple records of primitives in a shared contracts project. No behaviour, no domain types. Domain events stay in-process; integration events cross service boundaries.

## Patterns

### Source-Generated Mediator Setup

The `Mediator.SourceGenerator` analyzer goes in the **API (composition-root) project only** — it scans the whole compilation from there. Adding it to another project generates a second `AddMediator()` and fails the build with CS0121.

```csharp
// Program.cs
builder.Services.AddMediator(o => o.ServiceLifetime = ServiceLifetime.Scoped);

// Application — four interfaces, sealed record messages
public sealed record CreateOrderCommand(Guid CustomerId, IReadOnlyList<OrderLineDto> Lines)
    : ICommand<Result<Guid>>;

internal sealed class CreateOrderHandler(IOrderRepository orders, IOutboxRepository outbox, IUnitOfWork uow)
    : ICommandHandler<CreateOrderCommand, Result<Guid>>
{
    public async ValueTask<Result<Guid>> Handle(CreateOrderCommand command, CancellationToken ct)
    {
        // validate → create aggregate → orders.AddAsync → outbox.AddAsync → uow.SaveChangesAsync
    }
}
```

Why source-gen over convention discovery: Wolverine/MassTransit find handlers by scanning assemblies for a `Handle`/`Consume` signature at runtime — the AOT trimmer removes the reflection metadata and the handler silently never fires. Compile-time dispatch is both faster and trim-safe.

### Pipeline Behaviours

`Mediator` supports source-generated pipeline behaviours for cross-cutting concerns (validation, logging, metrics). They run in registration order around every handler — no reflection.

```csharp
public sealed class ValidationBehaviour<TMessage, TResponse>(IEnumerable<IValidator<TMessage>> validators)
    : IPipelineBehavior<TMessage, TResponse> where TMessage : notnull
{
    public async ValueTask<TResponse> Handle(TMessage message, MessageHandlerDelegate<TMessage, TResponse> next, CancellationToken ct)
    {
        foreach (var validator in validators)
        {
            var result = await validator.ValidateAsync(message, ct);
            if (!result.IsValid) throw new ValidationException(result.Errors);
        }
        return await next(message, ct);
    }
}

// Program.cs — registered explicitly, no assembly scan
builder.Services.AddSingleton(typeof(IPipelineBehavior<,>), typeof(ValidationBehaviour<,>));
```

### Integration Event Contracts

```csharp
// Contracts project — plain records, primitives only, shared across services
public sealed record OrderPlacedIntegrationEvent(Guid OrderId, Guid CustomerId, decimal Total, DateTimeOffset OccurredAt);
```

### Transactional Outbox Write

The command handler serializes the integration event (source-generated JSON, never raw `JsonSerializer.Serialize<T>`) and writes it to `dbo.OutboxMessages` through the **same** `UnitOfWork` connection and transaction as the aggregate change. One `SaveChangesAsync` commits both atomically.

```csharp
// Infrastructure/Persistence/OutboxRepository.cs
internal sealed class OutboxRepository(IUnitOfWork uow, IApplicationJsonSerializer json) : IOutboxRepository
{
    public async Task AddAsync(IDomainEvent evt, CancellationToken ct)
    {
        await using var cmd = new SqlCommand("dbo.Outbox_Insert", uow.Connection, uow.Transaction)
            { CommandType = CommandType.StoredProcedure };
        cmd.Parameters.AddWithValue("@Id", evt.EventId);
        cmd.Parameters.AddWithValue("@Type", evt.GetType().Name);
        cmd.Parameters.AddWithValue("@Payload", json.Serialize(evt));   // source-gen JSON
        cmd.Parameters.AddWithValue("@OccurredAt", evt.OccurredAt);
        await cmd.ExecuteNonQueryAsync(ct);
    }
}

// Handler — write state + outbox, then one commit (see clean-architecture skill)
await orders.AddAsync(order, ct);
foreach (var evt in order.DomainEvents) await outbox.AddAsync(evt, ct);
await uow.SaveChangesAsync(ct);   // aggregate rows + outbox rows commit together
```

### CDC Relay (Background Publisher)

A `BackgroundService` polls Change Data Capture for new outbox rows and publishes them to Service Bus. Because it is a Singleton, it must **not** inject the scoped `UnitOfWork`/repositories directly — it creates a scope per batch (see the `dependency-injection` skill).

```csharp
public sealed class OutboxRelay(
    IServiceScopeFactory scopes,
    ServiceBusSender sender,
    ResiliencePipeline pipeline) : BackgroundService     // Polly: timeout → circuit breaker → retry
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            using var scope = scopes.CreateScope();
            var reader = scope.ServiceProvider.GetRequiredService<IOutboxReader>();

            await foreach (var msg in reader.ReadUncheckpointedAsync(ct))   // ordered by CDC LSN
            {
                await pipeline.ExecuteAsync(async token =>
                    await sender.SendMessageAsync(new ServiceBusMessage(msg.Payload)
                        { MessageId = msg.Id.ToString() }, token), ct);      // MessageId = broker dedup key

                await reader.CheckpointAsync(msg.Lsn, ct);
            }

            await Task.Delay(TimeSpan.FromSeconds(1), ct);
        }
    }
}
```

Why CDC over polling a status column: CDC reads the transaction log, so the relay never contends with writers on the outbox table and preserves commit order via the LSN checkpoint.

### Idempotent Consumers

At-least-once delivery means a consumer can see the same message twice. Dedup on the message id before applying side effects.

```csharp
public async Task ConsumeAsync(OrderPlacedIntegrationEvent evt, Guid messageId, CancellationToken ct)
{
    if (await inbox.AlreadyProcessedAsync(messageId, ct)) return;   // seen this MessageId before → skip

    // ... apply the side effect (in the same transaction as the inbox insert) ...
    await inbox.MarkProcessedAsync(messageId, ct);
}
```

## Anti-patterns

### Dual-Writing State and Events

```csharp
// BAD — DB write and broker send in the same path; the event is lost if the send fails after commit
await orders.AddAsync(order, ct);
await serviceBusSender.SendMessageAsync(message, ct);

// GOOD — write the event to the outbox in the same transaction; the CDC relay publishes it later
foreach (var evt in order.DomainEvents) await outbox.AddAsync(evt, ct);
await uow.SaveChangesAsync(ct);
```

### Reflection-Based Handler Discovery

```csharp
// BAD — Wolverine/MassTransit scan assemblies for handler signatures at runtime; the AOT trimmer
// strips the metadata and the handler silently never fires
opts.Discovery.IncludeAssembly(typeof(Program).Assembly);

// GOOD — source-generated dispatch table; the generator sees every handler at compile time
builder.Services.AddMediator();   // Mediator.SourceGenerator in the API project only
```

### Behaviour in Message Contracts

```csharp
// BAD — logic on a message; contracts must be pure data shared across services
public sealed record OrderPlaced(Guid OrderId) { public decimal CalculateShipping() => /* ... */; }

// GOOD — messages are pure data
public sealed record OrderPlacedIntegrationEvent(Guid OrderId, Guid CustomerId, decimal Total, DateTimeOffset OccurredAt);
```

### Fire-and-Forget Publishing

```csharp
// BAD — no delivery guarantee; the event vanishes if the process dies
_ = Task.Run(() => sender.SendMessageAsync(message));

// GOOD — the outbox row is committed transactionally; the relay guarantees at-least-once delivery
await outbox.AddAsync(evt, ct);
await uow.SaveChangesAsync(ct);
```

## Non-AOT Fallback: Wolverine / MassTransit

For a service that is **not** AOT-published (e.g. a Blazor Server render host, or a legacy JIT service), Wolverine (MIT) bundles mediator + messaging + a built-in EF Core outbox with far less wiring, and MassTransit (commercial license from v9) offers `IConsumer<T>` + `AddEntityFrameworkOutbox`. Both rely on runtime reflection for handler discovery, so **do not use them on the AOT reference stack** — they compile but drop handlers when trimmed. If you adopt one, document that the service is a deliberate non-AOT exception.

## Decision Guide

| Scenario | Recommendation |
|----------|---------------|
| In-process command/query dispatch | Source-generated `Mediator`; generator in the API project only |
| Cross-cutting concern (validation, logging) | `IPipelineBehavior<,>`, registered explicitly |
| Reliable integration-event publishing | Transactional outbox (ADO.NET stored proc) + CDC relay |
| Publishing to the broker | `OutboxRelay` BackgroundService, Polly pipeline, `IServiceScopeFactory` |
| Handling duplicate delivery | Idempotent consumer + inbox dedup on `MessageId` |
| Message/event shape | Plain record of primitives in a shared `Contracts` project |
| Production broker | Azure Service Bus (duplicate detection enabled) |
| Non-AOT service needing mediator + messaging | Wolverine (MIT) — explicitly a non-AOT fallback |

## Related

- `clean-architecture` — where the outbox write sits in the command handler
- `ddd` — domain events vs integration events; the `AggregateRoot` event list
- `dependency-injection` — scoping a Scoped service inside the Singleton relay
- `resilience` — the Polly timeout → circuit breaker → retry pipeline
- `error-handling` — Result pattern for expected handler failures
