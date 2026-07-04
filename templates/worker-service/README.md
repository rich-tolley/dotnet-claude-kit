# Worker Service Template

## When to Use

Use this template when you're building:
- A background worker that processes messages from Azure Service Bus
- A hosted service that performs periodic or scheduled work
- The transactional-outbox CDC processor that publishes integration events
- A long-running process that reacts to events
- A headless service with no HTTP endpoints (aside from optional health checks)

## How to Use

1. Copy `CLAUDE.md` into the root of your .NET Worker Service project
2. Replace `[ProjectName]` with your actual project name
3. Update the **Tech Stack** section to match your dependencies
4. Remove optional items (Service Bus, Polly) from the tech stack if not used
5. Remove any skills references that don't apply to your project

## What's Included

This template configures Claude Code to build on the kit's reference stack — **Native-AOT Clean Architecture + tactical DDD + CQRS + Result pattern + ADO.NET/stored procedures**:

- Publish the worker with Native AOT (`PublishAot`) — workers AOT-publish cleanly
- Structure workers with proper `BackgroundService` inheritance and cancellation
- Create service scopes with `IServiceScopeFactory` inside long-running loops (never inject scoped services into a `BackgroundService`)
- Dispatch received messages / jobs to source-generated `Mediator` command handlers — never MediatR
- Access data with ADO.NET + stored procedures behind repository interfaces and a scoped `UnitOfWork` — no EF Core, no Dapper
- Use the Result pattern for expected failures and Polly pipelines for transient ones
- Deserialize message payloads with a source-generated `JsonSerializerContext`
- Follow structured logging with Serilog configured in code
- Write tests with handwritten in-memory fakes, and test the `BackgroundService` / DI graph directly
- Avoid common async pitfalls (`async void`, `Thread.Sleep`, fire-and-forget tasks)

## Customization

### Message Broker

The template consumes from Azure Service Bus via its SDK directly (AOT-safe with source-generated JSON). If you introduce a higher-level messaging library (Wolverine, MassTransit), verify its Native-AOT support first — many rely on runtime reflection and assembly scanning and will emit IL2026/IL3050 under `PublishAot`.

### Scheduled Jobs Only (No Message Broker)

Remove the Service Bus references and use `BackgroundService` implementations with `Task.Delay`-based loops (or `PeriodicTimer`) that dispatch a Mediator command each tick.

### Adding Health Checks

If your worker runs in Kubernetes or Azure Container Apps, add a minimal HTTP endpoint for health checks. Point checks at the resources the worker actually depends on:

```csharp
builder.Services.AddHealthChecks()
    .AddAzureServiceBusQueue(/* ... */)
    .AddCheck<SqlConnectionHealthCheck>("sql");

var app = builder.Build();
app.MapHealthChecks("/healthz");
```

Construct each health-check class directly in a unit test — a `WebApplicationFactory` that removes hosted services and health checks never exercises them.

### Simpler Fallback (EF Core)

If the worker is a thin, short-lived job with no AOT requirement, the deliberate simpler fallback is EF Core behind the same service layer. Run the `architecture-advisor` skill to confirm the trade-off, follow the `ef-core` skill, and document why you deviated.

### Adding Aspire Integration

Add the `aspire` skill reference and configure the worker as a project resource in the Aspire AppHost.
