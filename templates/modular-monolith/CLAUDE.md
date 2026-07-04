# [Project Name] — Modular Monolith

> Copy this file into your project root and customize the sections below.

## Project Context

This is a .NET 10 modular monolith. Each module internally follows the kit's reference architecture — **Native-AOT Clean Architecture + tactical DDD + CQRS via source-generated Mediator + Result pattern + ADO.NET/stored procedures + transactional outbox** (run the `architecture-advisor` skill for the rationale). The application is composed of independent modules that run in a single deployable Host but maintain strict boundaries — each module owns its features, data, and domain logic. Modules communicate only through integration events and shared contracts, never by direct cross-module method calls or shared database tables.

## Tech Stack

- **.NET 10** / C# 14 (`LangVersion=preview`)
- **Native AOT** — `PublishAot=true` on the Host, `WebApplication.CreateSlimBuilder(args)`, `IsAotCompatible`/`IsTrimmable` on every project. Zero runtime reflection.
- **ASP.NET Core Minimal APIs** — explicit `IEndpointRegistrar` per feature, registered in DI and looped in the Host's `Program.cs` (no assembly scanning)
- **Source-generated `Mediator`** (martinothamar) — intra-module command/query dispatch. Analyzer in the **Host project only**.
- **ADO.NET + stored procedures** (`Microsoft.Data.SqlClient`) — repository interfaces in each module's Domain, implementations in its Infrastructure, scoped `UnitOfWork` per module
- **Result pattern** — `Result<T>` / `Error(Code, Message)` mapped to HTTP status at the endpoint
- **Transactional outbox + CDC** — cross-module integration events written in the same transaction as the domain change, published by a `BackgroundService`
- **Source-generated JSON** — `JsonSerializerContext` per boundary
- **Serilog** — configured in code
- **xUnit v3** + **`WebApplicationFactory`** + handwritten in-memory fakes — testing (no Testcontainers, no EF in-memory provider)

## Architecture

Each module is internally layered (`Domain ← Application ← Infrastructure`); the Host is the single composition root and AOT-published.

```
src/
  [ProjectName].Host/                    # Composition root — wires all modules, AOT-published
    Program.cs                           # DI registration, middleware, IEndpointRegistrar loop
    appsettings.json

  [ProjectName].Shared/                  # Shared kernel (thin!) — contracts only
    Contracts/
      Events/                            # Integration event records (pure data)
    Common/
      Result.cs                          # Result pattern primitives
      Abstractions/                      # IEndpointRegistrar, cross-cutting interfaces

  Modules/
    [Module]/                            # e.g., Orders, Catalog, Identity
      [ProjectName].Modules.[Module].Domain/          # Aggregates, VOs, repo INTERFACES (no packages)
      [ProjectName].Modules.[Module].Application/      # Commands/queries by feature, references Domain
        Products/
          Commands/CreateProduct.cs
          Queries/GetProduct.cs
      [ProjectName].Modules.[Module].Infrastructure/   # ADO.NET repos, UnitOfWork, outbox, endpoints
        [Module]Module.cs                # Registration extension + IEndpointRegistrar groups

tests/
  Modules/
    [ProjectName].Modules.[Module].Tests/
      Endpoints/[Feature]/[Operation]Tests.cs
      Fakes/                             # InMemory repo, FakeUnitOfWork, FakeOutboxRepository
  [ProjectName].Integration.Tests/       # Cross-module integration tests over fakes
    Infrastructure/                      # Hosted services / DI graph tested directly
```

### Module Structure Convention

Each module exposes a single registration extension and registers its endpoint groups explicitly (no scanning):

```csharp
// Modules/Orders/[ProjectName].Modules.Orders.Infrastructure/OrdersModule.cs
public static class OrdersModule
{
    public static IServiceCollection AddOrdersModule(this IServiceCollection services, IConfiguration config)
    {
        services.AddScoped<IProductRepository, ProductRepository>();       // ADO.NET impl
        services.AddScoped<IUnitOfWork, UnitOfWork>();                     // owns SqlConnection/SqlTransaction
        services.AddSingleton<IEndpointRegistrar, OrderEndpoints>();       // explicit registration
        return services;
    }
}

// Endpoints group — explicit IEndpointRegistrar, no auto-discovery
public sealed class OrderEndpoints : IEndpointRegistrar
{
    public void Register(IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/orders").WithTags("Orders").RequireAuthorization();
        // Map order endpoints here, returning TypedResults union types
    }
}
```

### Feature File Convention

Each command/query lives in a single file inside the module's Application layer:

```csharp
public sealed record CreateOrderCommand(...) : ICommand<Result<Guid>>;

internal sealed class CreateOrderCommandHandler(IOrderRepository repo, IUnitOfWork uow, IOutboxRepository outbox)
    : ICommandHandler<CreateOrderCommand, Result<Guid>>
{
    public async ValueTask<Result<Guid>> Handle(CreateOrderCommand command, CancellationToken ct)
    {
        // validate → create aggregate → repo.Add → outbox.Add(integration event) → uow.SaveChanges
    }
}
```

### Module Communication

Modules communicate exclusively through integration events defined in the Shared contracts project. Events are written to the outbox in the same transaction as the domain change and published by the CDC processor — never dual-write to a broker in the handler path:

```csharp
// Shared/Contracts/Events/OrderCreated.cs — pure data, no behaviour
public sealed record OrderCreated(Guid OrderId, string CustomerId, decimal Total, DateTimeOffset CreatedAt);

// Orders module writes it to the outbox atomically with the aggregate
await outbox.AddAsync(ToOutboxMessage(new OrderCreated(order.Id, ...)), ct);
await unitOfWork.SaveChangesAsync(ct);

// Notifications module consumes via its own source-generated Mediator handler
internal sealed class OrderCreatedHandler(INotificationRepository repo, IUnitOfWork uow)
    : INotificationHandler<OrderCreated>
{
    public async ValueTask Handle(OrderCreated message, CancellationToken ct) { /* ... */ }
}
```

### Database Isolation

Each module owns its own schema and its own stored procedures (`{Module}_{Entity}_{Verb}`). Repositories call procedures via ADO.NET — never cross a schema boundary and never share tables between modules. A module's scoped `UnitOfWork` owns its `SqlConnection`/`SqlTransaction` so the aggregate write and its outbox row commit atomically.

## Coding Standards

- **C# 14 features** — Use primary constructors, collection expressions, `field` keyword, records, pattern matching
- **File-scoped namespaces** — Always
- **`var` for obvious types** — Use explicit types when the type isn't clear from context
- **Naming** — PascalCase for public members, `_camelCase` for private fields, suffix async methods with `Async`
- **No regions** — Ever
- **No comments for obvious code** — Only comment "why", never "what"
- **Module prefix** — Namespace all module types under `[ProjectName].Modules.[Module]`
- **Internal by default** — Module handlers, repositories, and endpoint groups should be `internal` where possible; expose only the module registration extension as `public`

## Skills

Load these dotnet-claude-kit skills for context:

- `modern-csharp` — C# 14 language features and idioms
- `architecture-advisor` — Prescribes the reference stack applied inside each module
- `clean-architecture` — Four-layer structure and dependency rules per module
- `ddd` — Aggregates, value objects, domain events, strongly-typed IDs
- `project-structure` — Solution layout, Directory.Build.props, central package management
- `minimal-api` — `IEndpointRegistrar` wiring, TypedResults, OpenAPI metadata
- `messaging` — Source-generated Mediator, transactional outbox, integration events between modules
- `dependency-injection` — Service registration patterns, module-scoped DI
- `error-handling` — Result pattern, Error factories, ProblemDetails
- `testing` — xUnit v3, WebApplicationFactory, in-memory fakes
- `configuration` — Options pattern, per-module configuration sections
- `serilog` / `opentelemetry` — Structured logging and telemetry
- `container-publish` — Native AOT Docker build for the Host
- `vertical-slice` — The simpler fallback (EF Core) when a module truly does not need AOT
- `workflow-mastery` — Parallel worktrees, verification loops, subagent patterns, context discipline
- `instinct-system` — Capture corrections, instincts, and discoveries as persistent learning
- `wrap-up` — Structured session handoff to `.claude/handoff.md`

## MCP Tools

> **Setup:** Install once globally with `dotnet tool install -g CWM.RoslynNavigator` and register with `claude mcp add --scope user cwm-roslyn-navigator -- cwm-roslyn-navigator --solution ${workspaceFolder}`. After that, these tools are available in every .NET project.

Use `cwm-roslyn-navigator` tools to minimize token consumption:

- **Before modifying a type** — Use `find_symbol` to locate it, `get_public_api` to understand its surface
- **Before adding a reference** — Use `find_references` to understand existing usage
- **To understand architecture** — Use `get_project_graph` to see project dependencies and verify module boundaries
- **To find implementations** — Use `find_implementations` instead of grep for interface/abstract class implementations
- **To check for errors** — Use `get_diagnostics` after changes
- **To verify module isolation** — Use `get_project_graph` to confirm modules do not reference each other directly

## Commands

```bash
# Build entire solution
dotnet build

# Run the host (development)
dotnet run --project src/[ProjectName].Host

# Run all tests
dotnet test

# Run tests for a specific module
dotnet test tests/Modules/[ProjectName].Modules.[Module].Tests

# Publish Native AOT
dotnet publish src/[ProjectName].Host -c Release -r linux-x64

# Format check
dotnet format --verify-no-changes
```

> Schema changes are versioned SQL migration scripts (per-module stored procedures + tables), applied by your migration runner — there is no `dotnet ef` step on this stack.

## Workflow

- **Plan first** — Enter plan mode for any non-trivial task (3+ steps or architecture decisions). Iterate until the plan is solid before writing code.
- **Verify before done** — Run `dotnet build` and `dotnet test` after changes. Use `get_diagnostics` via MCP to catch warnings, and publish AOT to catch trim/AOT warnings. Ask: "Would a staff engineer approve this?"
- **Fix bugs autonomously** — When given a bug report, investigate and fix it without hand-holding. Check logs, errors, failing tests — then resolve them.
- **Stop and re-plan** — If implementation goes sideways, STOP and re-plan. Don't push through a broken approach.
- **Use subagents** — Offload research, exploration, and parallel analysis to subagents. One task per subagent for focused execution.
- **Learn from corrections** — After any correction, capture the pattern in memory so the same mistake never recurs.

## Anti-patterns

Do NOT generate code that:

- Uses MediatR or reflection-based mediation — use source-generated `Mediator` (analyzer in the Host project only); MediatR emits IL2026/IL3050 under AOT
- Uses EF Core or Dapper on the AOT path — use ADO.NET calling stored procedures (`{Module}_{Entity}_{Verb}`); EF Core's AOT support is incomplete and Dapper maps by reflection
- Wraps a module's data access in a generic repository over an ORM — repository interfaces in the module's Domain, ADO.NET implementations in its Infrastructure, sharing a scoped `UnitOfWork`
- Discovers endpoints by assembly scanning (`app.MapEndpoints()`, `Assembly.GetTypes()`) — register each `IEndpointRegistrar` explicitly and loop them in Program.cs
- Defines endpoints inline in Program.cs — each feature gets its own group implementing `IEndpointRegistrar`
- Calls `JsonSerializer.Serialize<T>` without a source-generated context — register a `JsonSerializerContext` per boundary
- Injects a scoped service into a `Singleton`/`BackgroundService` — inject `IServiceScopeFactory` and create a scope per unit of work
- Dual-writes state and integration events — write the event to the outbox in the same SQL transaction; the CDC processor publishes afterwards
- Throws exceptions for expected failures — return a `Result<T>` mapped to HTTP status
- Uses `DateTime.Now` — use `TimeProvider` injection instead
- Creates `new HttpClient()` — use `IHttpClientFactory`
- Uses `async void` — always return `Task`
- Blocks with `.Result` or `.Wait()` — await instead
- Uses `Results.Ok()` — use `TypedResults.Ok()` for OpenAPI
- Returns domain entities from endpoints — always map to response DTOs
- Uses an in-memory database or Testcontainers for tests — use `WebApplicationFactory` over handwritten in-memory fakes, and test hosted services / health checks directly
- Catches bare `Exception` — let the single `IExceptionHandler` at the boundary catch the genuinely unexpected
- Uses string interpolation in log messages — use structured logging templates
- References another module's types or repositories — communicate via integration events and shared contracts only
- Shares database tables between modules — each module owns its schema
- Calls another module's handler directly — publish an integration event through the outbox
- Puts business logic in the Shared project — the shared kernel contains only contracts and primitives
