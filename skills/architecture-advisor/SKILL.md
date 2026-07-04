---
name: architecture-advisor
description: >
  The kit's reference architecture for new .NET 10 services: Native-AOT Clean
  Architecture (four layers) + tactical DDD + CQRS via source-generated Mediator +
  Result pattern + ADO.NET/stored procedures + transactional outbox. This is the
  recommended default — the skill prescribes the stack, explains the reasoning, and
  says when to deviate to something simpler.
  Load this skill when the user asks "which architecture", "choose architecture",
  "set up project", "new project", "how should I structure this", "restructure",
  "AOT architecture", or before any architecture-specific skill (clean-architecture,
  ddd, messaging). Always load BEFORE those.
---

# Architecture Advisor

## Core Principles

1. **Default to the reference stack** — For a new long-lived .NET 10 service, recommend **Native-AOT Clean Architecture + tactical DDD + CQRS (source-generated Mediator) + Result pattern + ADO.NET/stored procedures + transactional outbox**. It is proven in production and every other kit skill is written to fit it. Don't reinvent it per project; right-size *within* it.
2. **AOT is the forcing function** — `PublishAot=true` is the constraint every other decision flows from: cold starts under 100 ms and a sub-30 MB memory baseline on Azure Container Apps, but **zero runtime reflection**. That single rule eliminates MediatR, EF Core, Dapper, Newtonsoft.Json, and reflection-based config — and mandates source generation for mediation, JSON, and endpoint wiring.
3. **Dependencies point inward** — `Domain ← Application ← Infrastructure ← API`. Domain references *no NuGet packages*. Application references Domain only. The API is the only composition root. The rule is enforced structurally by project references, not by convention.
4. **Errors are values, not exceptions** — Expected failures (not found, validation, conflict) return `Result<T>`; exceptions are reserved for the genuinely unexpected and caught once at the boundary. Explicit control flow, cheap, and greppable error codes.
5. **Never dual-write** — A state change and its integration event commit in one SQL transaction via the outbox table. A background processor publishes to the broker afterwards. Writing to the database and the broker in the same code path loses or phantoms events.
6. **Deviate deliberately** — If AOT is not a requirement and the domain is thin (short-lived MVP, CRUD-only, 1–3 devs), a single-project **Vertical Slice** app with EF Core is the legitimate fallback (see the `vertical-slice` skill). That is the exception; document why you took it.

## When the Reference Stack Fits (and When to Simplify)

| Signal | Reference stack | Simplify to VSA |
|--------|----------------|-----------------|
| System lifetime | 5+ years, product | < 2 years, MVP/prototype |
| Domain complexity | Invariants across entities, ubiquitous language | Per-entity CRUD |
| Cold-start / cost sensitivity | Scale-to-zero, serverless containers | Always-on, cost not driven by startup |
| Integration events | Publishes events other services consume | No async integration |
| Team | Comfortable with layered + DDD | Junior/mixed, speed over structure |

High domain complexity or an AOT/cold-start requirement wins — take the full stack. When signals genuinely all point low, start with VSA and evolve (extract Domain + Application layers when handler logic outgrows the slice).

## Patterns

### The Four Layers

| Project suffix | Layer | May reference |
|----------------|-------|---------------|
| `.Domain` | Domain — aggregates, value objects, domain events, repository interfaces | (nothing) |
| `.Application` | Application — commands/queries, handlers, abstractions | `.Domain` |
| `.Infrastructure` | Infrastructure — ADO.NET, Service Bus, config | `.Application`, `.Domain` |
| `.Api` | Composition root — `Program.cs`, endpoints, DI, middleware | all of the above |

Inside `Application`, organize by feature (`Products/Commands/`, `Products/Queries/`), not by technical type. Layers at the project level; features within.

### AOT Project Setup

Every project is AOT-clean; the API is AOT-published.

```xml
<!-- all projects -->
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

`Program.cs` uses `WebApplication.CreateSlimBuilder(args)` (not `CreateBuilder`). `CreateSlimBuilder` wires no Kestrel HTTPS — keep the service HTTP-only behind TLS-terminating ingress and never advertise an `https://` URL in `launchSettings.json` (Aspire binds every URL it finds there and will crash on one).

### CQRS via Source-Generated Mediator

Use `Mediator` by martinothamar (`Mediator.Abstractions` + `Mediator.SourceGenerator`), not MediatR. The generator builds a static dispatch table at compile time — no reflection.

```csharp
// Application — four interfaces, sealed record messages
public sealed record CreateProductCommand(string Name, string Sku, decimal Amount) : ICommand<Result<Guid>>;

public sealed class CreateProductCommandHandler(IProductRepository repo, IUnitOfWork uow)
    : ICommandHandler<CreateProductCommand, Result<Guid>>
{
    public async ValueTask<Result<Guid>> Handle(CreateProductCommand command, CancellationToken ct)
    {
        // validate → check rules → create aggregate → persist → write outbox → SaveChanges
    }
}
```

**Critical placement rule:** `Mediator.SourceGenerator` (an analyzer) goes in the **API project only**. The API references Application, so the generator sees every handler from that one compilation. Adding it to Application too generates a second `AddMediator()` and fails the build with CS0121.

### Tactical DDD Building Blocks

- **Aggregate root** — the consistency boundary; all state changes go through public methods. A `static Create()` factory enforces invariants and raises domain events; a separate `static Rehydrate()` reconstructs a known-valid row from the database (no events, no rules). The private parameterless constructor needs `#pragma warning disable CS8618` and `= null!` on reference-type properties. C# 14's `field` keyword keeps private setters readable.
- **Value objects** — immutable, equality-by-value; a private constructor plus `static Create(...) → Result<T>` that owns validation (`Sku`, `Money`, `ProductName`).
- **Strongly-typed IDs** — `readonly record struct ProductId(Guid Value)` with `New()`, `From(Guid)`, and an implicit cast to `Guid`. Prevents mixing IDs at compile time.
- **Domain events** — a non-positional abstract `DomainEvent` base stamps `EventId`/`OccurredAt` in its constructor; derived events are simple positional records.

Repository *interfaces* live in Domain (`IProductRepository`); implementations live in Infrastructure. Handlers orchestrate; aggregates decide.

### Result Pattern

```csharp
public sealed record Error(string Code, string Message)
{
    public static Error NotFound(string resource, object id) => new($"{resource}.NotFound", $"{resource} '{id}' was not found.");
    public static Error Validation(string field, string msg)  => new($"Validation.{field}", msg);
    public static Error Conflict(string message)              => new("Conflict", message);
}
// Result<T> has implicit conversions from T (Success) and Error (Failure).
return Error.Conflict("A product with this SKU already exists.");   // no exception thrown
```

Endpoints map `Error.Code` to HTTP status: `*.NotFound` → 404, `Validation.*` → 400, `Conflict` → 409, everything else → 500 (via a single `IExceptionHandler` for the genuinely unexpected).

### Data Access — ADO.NET + Stored Procedures

EF Core's AOT support is incomplete and Dapper maps by reflection, so use `Microsoft.Data.SqlClient` directly. Every query and command calls a **stored procedure** (`CommandType.StoredProcedure`) named `{Entity}_{Verb}` — never runtime-built SQL text. `Product.Rehydrate(...)` maps rows by column index. A **scoped** `UnitOfWork` owns the `SqlConnection`/`SqlTransaction`; command repositories share it so the aggregate write and the outbox row commit atomically. Query handlers open a read-only connection via a `ConnectionFactory` and return DTOs — they never load aggregates.

### Transactional Outbox + CDC

Command handlers write the integration-event payload to `dbo.OutboxMessages` in the same transaction as the domain change. A `BackgroundService` reads new rows via SQL Server Change Data Capture (checkpointed by LSN) and publishes to Service Bus behind a Polly resilience pipeline (timeout → circuit breaker → retry). At-least-once delivery; broker duplicate detection + idempotent consumers cover re-delivery.

### Endpoint Registration Without Reflection

AOT forbids `Assembly.GetTypes()` scanning, so there is no auto-discovery. Each endpoint group implements `IEndpointRegistrar` and is registered explicitly; `Program.cs` loops the registrations in deterministic order.

```csharp
builder.Services.AddSingleton<IEndpointRegistrar, ProductEndpoints>();
// ...
foreach (var registrar in app.Services.GetServices<IEndpointRegistrar>())
    registrar.Register(app);
```

Handlers return `TypedResults` union types so the OpenAPI schema is generated correctly.

### AOT-Safe Serialization

`System.Text.Json` source generation only. Register a `JsonSerializerContext` per boundary: one in Application for integration-event payloads (accessed through a typed `IApplicationJsonSerializer`, never raw `JsonSerializer.Serialize<T>`), one in the API for HTTP types (`ConfigureHttpJsonOptions`). A single shared context would force Application to reference the API (circular).

### Cross-Cutting

OpenAPI + Scalar (per-version documents, no Swashbuckle) → `openapi`, `scalar`, `api-versioning`. Structured logging → `serilog` (configure sinks in code, not `ReadFrom.Configuration` which uses reflection; avoid `{@obj}` destructuring under AOT). Telemetry → `opentelemetry`. Auth → `authentication` (Entra ID JWT bearer, `.RequireAuthorization()` on every group). Resilience → `resilience`. Local orchestration → `aspire`. Container publish → `container-publish`.

## Anti-patterns

### Reflection-Based Mediation Under AOT

```csharp
// BAD — MediatR scans assemblies at runtime; IL2026/IL3050, fails when AOT-published
builder.Services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(asm));

// GOOD — source-generated dispatch table, generator in the API project only
builder.Services.AddMediator();
```

### EF Core / Dapper Where AOT Is Required

```csharp
// BAD — EF Core AOT support is incomplete; Dapper maps by reflection
var order = await db.Orders.FirstOrDefaultAsync(o => o.Id == id, ct);

// GOOD — ADO.NET calling a stored procedure, column-index mapping
await using var cmd = new SqlCommand("dbo.Product_GetById", conn) { CommandType = CommandType.StoredProcedure };
```

### Reflection Endpoint/Type Scanning

```csharp
// BAD — auto-discovery scans the assembly; breaks trimming/AOT
app.MapEndpointsByScanningAssembly();

// GOOD — explicit IEndpointRegistrar registrations, looped in Program.cs
builder.Services.AddSingleton<IEndpointRegistrar, ProductEndpoints>();
```

### Exceptions for Expected Failures

```csharp
// BAD — control flow by exception; expensive, implicit, noisy in logs
if (existing is not null) throw new ConflictException("SKU exists");

// GOOD — Result value; mapped to 409 at the endpoint
if (existing is not null) return Error.Conflict("SKU exists");
```

### A Singleton Consuming a Scoped Service

```csharp
// BAD — BackgroundService (Singleton) taking a Scoped dependency; host throws at startup
public sealed class OutboxProcessor(ConnectionFactory factory) : BackgroundService { }

// GOOD — inject IServiceScopeFactory, create a scope per unit of work
public sealed class OutboxProcessor(IServiceScopeFactory scopes) : BackgroundService
{
    private async Task PollAsync(CancellationToken ct)
    {
        using var scope = scopes.CreateScope();
        var factory = scope.ServiceProvider.GetRequiredService<ConnectionFactory>();
    }
}
```

### Dual-Writing State and Events

```csharp
// BAD — DB write and broker send in the same path; one can fail after the other
await repository.AddAsync(order, ct);
await serviceBusSender.SendAsync(evt, ct);   // lost event if this throws after commit

// GOOD — write the event to the outbox in the same transaction; publish asynchronously
await outboxRepository.AddAsync(ToOutboxMessage(evt), ct);
await unitOfWork.SaveChangesAsync(ct);
```

## Decision Guide

| Scenario | Recommendation |
|----------|---------------|
| New long-lived .NET 10 service | Full reference stack (AOT Clean + DDD + CQRS + outbox) |
| Cold-start / scale-to-zero / cost-sensitive | Reference stack — `PublishAot=true`, `CreateSlimBuilder` |
| Mediation | Source-generated `Mediator`; analyzer in API project only |
| Persistence | ADO.NET + stored procedures; scoped `UnitOfWork`; repo interfaces in Domain |
| Expected failure (not found/validation/conflict) | `Result<T>` + `Error` factory, mapped to HTTP status |
| Publishing integration events | Transactional outbox + CDC processor + resilience pipeline |
| Endpoint wiring | Explicit `IEndpointRegistrar` registrations (no scanning) |
| Serialization | Source-generated `JsonSerializerContext` per boundary |
| Background work needing scoped services | Inject `IServiceScopeFactory`, scope per iteration |
| Thin CRUD / short-lived MVP, no AOT need | Vertical Slice + EF Core (`vertical-slice`) — deliberate exception |

## Related

- `clean-architecture` — layer boundaries and dependency rules in depth
- `ddd` — aggregates, value objects, domain events
- `messaging` — source-generated Mediator, pipeline behaviours, outbox
- `error-handling` — Result pattern, ProblemDetails, exception boundary
- `vertical-slice` — the simpler fallback when the full stack is overkill
- `container-publish` / `aspire` — AOT Docker build and local orchestration
