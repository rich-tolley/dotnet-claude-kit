# [Project Name] — Worker Service

> Copy this file into your project root and customize the sections below.

## Project Context

This is a .NET 10 Worker Service that runs long-lived background tasks. It may consume messages from a broker (Azure Service Bus), execute scheduled/recurring jobs, or run the transactional-outbox CDC processor. It follows the kit's reference architecture — **Native-AOT Clean Architecture + tactical DDD + CQRS via source-generated Mediator + Result pattern + ADO.NET/stored procedures** (run the `architecture-advisor` skill for the rationale). Workers AOT-publish cleanly. The process is headless with no HTTP endpoints (aside from optional health checks).

## Tech Stack

- **.NET 10** / C# 14 (`LangVersion=preview`)
- **Native AOT** — `PublishAot=true`, `Host.CreateApplicationBuilder(args)`, `IsAotCompatible`/`IsTrimmable` on every project. Zero runtime reflection.
- **BackgroundService / IHostedService** — hosting model for background workers
- **Source-generated `Mediator`** (martinothamar) — dispatch received messages / jobs to command handlers. Analyzer in the **Worker (composition-root) project only**.
- **ADO.NET + stored procedures** (`Microsoft.Data.SqlClient`) — repository interfaces in Domain, implementations in Infrastructure, scoped `UnitOfWork`
- **Result pattern** — `Result<T>` / `Error(Code, Message)` for expected failures
- **Azure Service Bus** (optional) — message consumption; see the AOT caveat below
- **Polly** — resilience and retry policies for transient failures (timeout → circuit breaker → retry)
- **Source-generated JSON** — `JsonSerializerContext` for message payloads (never raw `JsonSerializer.Serialize<T>`)
- **Serilog** — configured in code (not `ReadFrom.Configuration`)
- **xUnit v3** + handwritten in-memory fakes — testing (no Testcontainers, no EF in-memory provider)

> **Broker AOT caveat:** Many messaging libraries (Wolverine, MassTransit) rely on runtime reflection/assembly scanning and emit IL2026/IL3050 under Native AOT. Prefer the Azure Service Bus SDK directly with source-generated JSON, or verify your chosen library's AOT support before enabling `PublishAot`.

## Architecture

Layer projects; dependencies point inward (`Domain ← Application ← Infrastructure ← Worker`).

```
src/
  [ProjectName].Domain/         # Aggregates, value objects, repository INTERFACES. No packages.
  [ProjectName].Application/    # Commands/queries + handlers by feature. References Domain.
    Orders/
      Commands/ProcessOrder.cs
  [ProjectName].Infrastructure/ # ADO.NET repos, UnitOfWork, Service Bus client. References Application.
  [ProjectName].Worker/         # Composition root — Program.cs, BackgroundService workers,
    Workers/                    #   message pump, DI, JsonSerializerContext.
      [WorkerName]Worker.cs     # BackgroundService implementations
    Program.cs
    appsettings.json
tests/
  [ProjectName].Tests/
    Workers/[WorkerName]WorkerTests.cs   # Worker tested DIRECTLY (see below)
    Handlers/[Operation]Tests.cs
    Fakes/                               # InMemory repo, FakeUnitOfWork, FakeMessageSource
```

### BackgroundService Convention

Each worker inherits from `BackgroundService`, creates a scope per unit of work (never injects scoped services directly), and dispatches to a Mediator handler:

```csharp
public sealed class OrderProcessingWorker(
    IServiceScopeFactory scopeFactory,
    ILogger<OrderProcessingWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        logger.LogInformation("OrderProcessingWorker started");

        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                using var scope = scopeFactory.CreateScope();
                var mediator = scope.ServiceProvider.GetRequiredService<IMediator>();
                await mediator.Send(new ProcessPendingOrdersCommand(), stoppingToken);
            }
            catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
            {
                // Graceful shutdown — not an error
            }
            catch (Exception ex)
            {
                logger.LogError(ex, "Error processing orders");
            }

            await Task.Delay(TimeSpan.FromSeconds(30), stoppingToken);
        }
    }
}
```

### Message Handling Convention

A message pump receives from the broker and dispatches to a source-generated Mediator command handler. Deserialize with a source-generated `JsonSerializerContext`, and wrap broker/DB calls in a Polly pipeline. Consumers must be idempotent (at-least-once delivery + broker dedup):

```csharp
public sealed record OrderCreated(Guid OrderId, string CustomerId) : ICommand<Result>;

internal sealed class OrderCreatedHandler(IOrderRepository repo, IUnitOfWork uow)
    : ICommandHandler<OrderCreated, Result>
{
    public async ValueTask<Result> Handle(OrderCreated message, CancellationToken ct)
    {
        // idempotent: check if already processed → apply → uow.SaveChanges
    }
}
```

## Coding Standards

- **C# 14 features** — Use primary constructors, collection expressions, `field` keyword, records, pattern matching
- **File-scoped namespaces** — Always
- **`var` for obvious types** — Use explicit types when the type isn't clear from context
- **Naming** — PascalCase for public members, `_camelCase` for private fields, suffix async methods with `Async`
- **No regions** — Ever
- **No comments for obvious code** — Only comment "why", never "what"
- **Scoped services in workers** — Always create a scope via `IServiceScopeFactory` inside `ExecuteAsync`; never inject scoped services directly into a `BackgroundService`
- **Seal worker and handler classes** — Use `sealed` on classes that are not designed for inheritance

## Skills

Load these dotnet-claude-kit skills for context:

- `modern-csharp` — C# 14 language features and idioms
- `architecture-advisor` — Prescribes the reference stack applied to worker internals
- `clean-architecture` — Four-layer structure and dependency rules
- `ddd` — Aggregates, value objects, domain events
- `messaging` — Source-generated Mediator, transactional outbox, integration events, broker configuration
- `error-handling` — Result pattern, Error factories
- `resilience` — Polly pipelines (timeout → circuit breaker → retry)
- `serilog` / `opentelemetry` — Structured logging and telemetry
- `container-publish` / `docker` — Native AOT multi-stage Dockerfile, health checks
- `configuration` — Options pattern, secrets management, environment-specific config
- `dependency-injection` — Service lifetimes, `IServiceScopeFactory`, registration patterns
- `testing` — xUnit v3, in-memory fakes, testing hosted services directly
- `vertical-slice` — The simpler fallback (EF Core) when AOT is not needed
- `workflow-mastery` — Parallel worktrees, verification loops, subagent patterns, context discipline
- `instinct-system` — Capture corrections, instincts, and discoveries as persistent learning
- `wrap-up` — Structured session handoff to `.claude/handoff.md`

## MCP Tools

> **Setup:** Install once globally with `dotnet tool install -g CWM.RoslynNavigator` and register with `claude mcp add --scope user cwm-roslyn-navigator -- cwm-roslyn-navigator --solution ${workspaceFolder}`. After that, these tools are available in every .NET project.

Use `cwm-roslyn-navigator` tools to minimize token consumption:

- **Before modifying a type** — Use `find_symbol` to locate it, `get_public_api` to understand its surface
- **Before adding a reference** — Use `find_references` to understand existing usage
- **To understand architecture** — Use `get_project_graph` to see project dependencies
- **To find implementations** — Use `find_implementations` instead of grep for interface/abstract class implementations
- **To check for errors** — Use `get_diagnostics` after changes

## Commands

```bash
# Build
dotnet build

# Run (development)
dotnet run --project src/[ProjectName].Worker

# Run tests
dotnet test

# Publish Native AOT
dotnet publish src/[ProjectName].Worker -c Release -r linux-x64

# Docker build
docker build -t [project-name]-worker .

# Format check
dotnet format --verify-no-changes
```

## Workflow

- **Plan first** — Enter plan mode for any non-trivial task (3+ steps or architecture decisions). Iterate until the plan is solid before writing code.
- **Verify before done** — Run `dotnet build` and `dotnet test` after changes. Use `get_diagnostics` via MCP to catch warnings, and publish AOT to catch trim/AOT warnings. Ask: "Would a staff engineer approve this?"
- **Fix bugs autonomously** — When given a bug report, investigate and fix it without hand-holding. Check logs, errors, failing tests — then resolve them.
- **Stop and re-plan** — If implementation goes sideways, STOP and re-plan. Don't push through a broken approach.
- **Use subagents** — Offload research, exploration, and parallel analysis to subagents. One task per subagent for focused execution.
- **Learn from corrections** — After any correction, capture the pattern in memory so the same mistake never recurs.

## Anti-patterns

Do NOT generate code that:

- Uses a reflection-based messaging library (Wolverine, MassTransit) on the AOT path — use the Service Bus SDK directly with source-generated JSON, or verify AOT support first (IL2026/IL3050 otherwise)
- Uses MediatR for dispatch — use source-generated `Mediator` (analyzer in the Worker project only)
- Uses EF Core or Dapper on the AOT path — use ADO.NET calling stored procedures; EF Core's AOT support is incomplete and Dapper maps by reflection
- Calls `JsonSerializer.Serialize<T>` / `Deserialize<T>` without a source-generated context — register a `JsonSerializerContext` for message payloads
- Injects scoped services into `BackgroundService` directly — create a scope with `IServiceScopeFactory` per iteration
- Processes messages non-idempotently — delivery is at-least-once; check for prior processing and rely on broker dedup
- Throws exceptions for expected failures — return a `Result<T>`
- Uses `async void` in `BackgroundService` — `ExecuteAsync` returns `Task`; all internal methods must also return `Task`
- Ignores `CancellationToken` — always pass `stoppingToken` through the entire call chain; check `IsCancellationRequested` in loops
- Swallows `OperationCanceledException` silently — only catch it when `stoppingToken.IsCancellationRequested` is true (graceful shutdown); rethrow otherwise
- Uses `Thread.Sleep` — use `Task.Delay` with a cancellation token
- Uses `DateTime.Now` — use `TimeProvider` injection instead
- Creates `new HttpClient()` — use `IHttpClientFactory`
- Blocks with `.Result` or `.Wait()` — await instead
- Uses bare `while (true)` loops — always use `while (!stoppingToken.IsCancellationRequested)`
- Uses string interpolation in log messages — use structured logging templates (`LogInformation("Processing {OrderId}", id)`)
- Catches bare `Exception` without logging — always log the exception; let fatal errors propagate
- Creates fire-and-forget tasks with `_ = DoWorkAsync()` — always await or track tasks to observe exceptions
- Uses an in-memory database or Testcontainers for tests — use handwritten in-memory fakes and test the `BackgroundService` directly (build `AddInfrastructure()` with `validateScopes: true` and resolve `IHostedService`)
