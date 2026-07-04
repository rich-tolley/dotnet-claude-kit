---
alwaysApply: true
description: >
  Enforces the AOT-first reference architecture: dependency direction, layer/feature
  organization, data access, endpoint wiring, and module boundary rules.
---

# Architecture Rules

## Reference Stack First

- **Default new services to the kit's reference architecture — use the architecture-advisor skill.** For a long-lived .NET 10 service the default is Native-AOT Clean Architecture (four layers) + tactical DDD + CQRS via source-generated Mediator + Result pattern + ADO.NET/stored procedures + transactional outbox. Simplify to Vertical Slice + EF Core only when AOT is not required and the domain is thin — and say why.

## AOT Is the Constraint

- **Assume `PublishAot=true` — no runtime reflection.** Every type in JSON serialization, DI, mediation, and routing is registered at compile time. This is why MediatR, EF Core, Dapper, Newtonsoft.Json, and reflection-based config are out.

```csharp
// DO — source-generated mediator (analyzer in the API project only)
builder.Services.AddMediator();

// DON'T — MediatR scans assemblies at runtime; IL2026/IL3050 under AOT
builder.Services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(asm));
```

## Data Access

- **ADO.NET + stored procedures, not EF Core.** EF Core's AOT support is incomplete and Dapper maps by reflection. Use `Microsoft.Data.SqlClient` directly; every query/command calls a stored procedure named `{Entity}_{Verb}` — never build SQL text at runtime.
- **Repository interfaces in Domain, implementations in Infrastructure.** A scoped `UnitOfWork` owns the `SqlConnection`/`SqlTransaction` so the aggregate write and the outbox row commit atomically.

```csharp
// DO — stored procedure via ADO.NET, column-index mapping
await using var cmd = new SqlCommand("dbo.Product_GetById", conn)
    { CommandType = CommandType.StoredProcedure };

// DON'T — EF Core / inline SQL text on the AOT path
var order = await db.Orders.FirstOrDefaultAsync(o => o.Id == id, ct);
```

## Endpoint Organization

- **Every endpoint group implements `IEndpointRegistrar` and is registered explicitly.** AOT forbids assembly scanning, so there is no auto-discovery. Register each group in DI and loop the registrations in `Program.cs`.
- **Never define endpoints inline in `Program.cs`.** Each feature/resource gets a dedicated `*Endpoints.cs` file implementing `IEndpointRegistrar`.

```csharp
// DO — explicit registration, deterministic order, no reflection
builder.Services.AddSingleton<IEndpointRegistrar, ProductEndpoints>();
foreach (var r in app.Services.GetServices<IEndpointRegistrar>()) r.Register(app);

// DON'T — reflection-based auto-discovery breaks trimming/AOT
app.MapEndpointsByScanningAssembly();
```

## Project Organization

- **Layer projects, feature folders inside.** Split into `.Domain`, `.Application`, `.Infrastructure`, `.Api` projects; organize *within* Application by feature (`Products/Commands/`, `Products/Queries/`), not by technical type.
- **Dependency direction is inward.** `Domain ← Application ← Infrastructure ← API`. Domain references no NuGet packages. Application references Domain only. The API is the only composition root. Never reverse these arrows.
- **Module boundaries enforced through project references.** If two modules should not couple, they must not have a project reference. Communicate across boundaries via integration events or a shared contracts project.

## Errors and Events

- **Expected failures return `Result<T>`, not exceptions.** Not-found, validation, and conflict are values mapped to HTTP status at the endpoint; exceptions are for the genuinely unexpected, caught once at the boundary.
- **Never dual-write state and integration events.** Write the event to the outbox table in the same SQL transaction as the domain change; a background processor publishes to the broker afterwards.

## Shared Kernel

- **Shared kernel contains only contracts, never business logic.** Interfaces, DTOs, and integration-event definitions only. Domain logic belongs in the owning module — leaking it into shared projects creates hidden coupling.

```csharp
// DO — shared kernel has contracts
public interface IOrderPlaced { Guid OrderId { get; } DateTimeOffset OccurredAt { get; } }

// DON'T — shared kernel has domain logic
public static class PricingCalculator { /* business rules */ }
```
