# [Project Name] — Web API

> Copy this file into your project root and customize the sections below.

## Project Context

This is a .NET 10 REST API built on the kit's reference architecture: **Native-AOT Clean Architecture (four layer projects) + tactical DDD + CQRS via source-generated Mediator + Result pattern + ADO.NET/stored procedures + transactional outbox**. Run the `architecture-advisor` skill for the full rationale. This is the single default; deviate to Vertical Slice + EF Core (the `vertical-slice` skill) only when AOT is not required and the domain is thin — and document why.

## Tech Stack

- **.NET 10** / C# 14 (`LangVersion=preview`)
- **Native AOT** — `PublishAot=true`, `WebApplication.CreateSlimBuilder(args)`, `IsAotCompatible`/`IsTrimmable` on every project. Zero runtime reflection. HTTP-only behind TLS-terminating ingress.
- **ASP.NET Core Minimal APIs** — explicit `IEndpointRegistrar` per feature, registered in DI and looped in `Program.cs` (no assembly scanning)
- **Source-generated `Mediator`** (martinothamar: `Mediator.Abstractions` + `Mediator.SourceGenerator`) — `ICommand`/`IQuery`/`ICommandHandler`/`IQueryHandler`. Analyzer in the **API project only**.
- **ADO.NET + stored procedures** (`Microsoft.Data.SqlClient`) — repository interfaces in Domain, implementations in Infrastructure, scoped `UnitOfWork`
- **Result pattern** — `Result<T>` / `Error(Code, Message)`; errors mapped to HTTP status at the endpoint
- **Transactional outbox + CDC** — integration events written in the same transaction, published by a `BackgroundService`
- **Source-generated JSON** — `JsonSerializerContext` per boundary (never raw `JsonSerializer.Serialize<T>`)
- **OpenAPI + Scalar** — `Microsoft.AspNetCore.OpenApi` (no Swashbuckle)
- **Serilog** — configured in code (not `ReadFrom.Configuration`)
- **xUnit v3** + **`WebApplicationFactory`** + handwritten in-memory fakes — testing (no Testcontainers, no EF in-memory provider)

## Architecture

Four layer projects; dependencies point inward (`Domain ← Application ← Infrastructure ← Api`). Feature folders live **inside** `.Application`, never as a top-level layout.

```
src/
  [ProjectName].Domain/         # Aggregates, value objects, domain events, strongly-typed IDs,
                                #   repository INTERFACES. References NO NuGet packages.
  [ProjectName].Application/    # Commands/queries + handlers organized by feature, abstractions.
    Products/                   #   References Domain only.
      Commands/
        CreateProduct.cs        # Command + Handler + validation
      Queries/
        GetProduct.cs           # Query + Handler + read DTO
  [ProjectName].Infrastructure/ # ADO.NET repos, UnitOfWork, outbox, Service Bus, config.
                                #   References Application + Domain.
  [ProjectName].Api/            # Composition root — Program.cs, IEndpointRegistrar groups,
                                #   DI, middleware, JsonSerializerContext. References all.
```

### Tests

```
tests/
  [ProjectName].Tests/
    Endpoints/
      [Feature]/
        [Operation]Tests.cs     # Real HTTP pipeline via WebApplicationFactory over fakes
    Fakes/
      InMemoryProductRepository.cs   # Enforces real behaviour (e.g. SKU uniqueness)
      FakeUnitOfWork.cs              # Exposes SaveCallCount
      FakeOutboxRepository.cs        # Exposes published messages
    Infrastructure/
      OutboxProcessorTests.cs        # Hosted services / DI graph tested DIRECTLY
      HealthCheckTests.cs
```

## Coding Standards

- **C# 14 features** — Use primary constructors, collection expressions, `field` keyword, records, pattern matching
- **File-scoped namespaces** — Always
- **`var` for obvious types** — Use explicit types when the type isn't clear from context
- **Naming** — PascalCase for public members, `_camelCase` for private fields, suffix async methods with `Async`
- **No regions** — Ever
- **No comments for obvious code** — Only comment "why", never "what"

## Skills

Load these dotnet-claude-kit skills for context:

- `modern-csharp` — C# 14 language features and idioms
- `architecture-advisor` — Run for new projects; prescribes and explains the reference stack
- `clean-architecture` — Four-layer project structure and dependency rules
- `ddd` — Aggregates, value objects, domain events, strongly-typed IDs
- `messaging` — Source-generated Mediator, pipeline behaviours, transactional outbox
- `minimal-api` — `IEndpointRegistrar` wiring, TypedResults, OpenAPI metadata
- `error-handling` — Result pattern, Error factories, ProblemDetails
- `container-publish` — Native AOT Docker build and publish
- `openapi` / `scalar` / `api-versioning` — API documentation and versioning
- `authentication` — Entra ID JWT bearer, `.RequireAuthorization()` per group
- `serilog` / `opentelemetry` — Structured logging and telemetry
- `configuration` — Options pattern, Azure App Configuration + Key Vault
- `dependency-injection` — Service registration, scoped vs singleton lifetimes
- `testing` — xUnit v3, WebApplicationFactory, in-memory fakes
- `vertical-slice` — The simpler fallback (EF Core) when AOT is not needed
- `workflow-mastery` — Parallel worktrees, verification loops, subagent patterns, context discipline
- `instinct-system` — Capture corrections, instincts, and discoveries as persistent learning
- `wrap-up` — Structured session handoff to `.claude/handoff.md`

## MCP Tools

> **Setup:** Install once globally with `dotnet tool install -g CWM.RoslynNavigator` and register with `claude mcp add --scope user cwm-roslyn-navigator -- cwm-roslyn-navigator --solution ${workspaceFolder}`. After that, these tools are available in every .NET project.

Use `cwm-roslyn-navigator` tools to minimize token consumption:

- **Before modifying a type** — Use `find_symbol` to locate it, `get_public_api` to understand its surface
- **Before adding a reference** — Use `find_references` to understand existing usage
- **To understand architecture** — Use `get_project_graph` to see project dependencies and verify the inward dependency direction
- **To find implementations** — Use `find_implementations` instead of grep for interface/abstract class implementations
- **To check for errors** — Use `get_diagnostics` after changes

## Commands

```bash
# Build
dotnet build

# Run (development)
dotnet run --project src/[ProjectName].Api

# Run tests
dotnet test

# Publish Native AOT
dotnet publish src/[ProjectName].Api -c Release -r linux-x64

# Format check
dotnet format --verify-no-changes
```

> Schema changes are versioned SQL migration scripts (stored procedures + tables), applied by your migration runner — there is no `dotnet ef` step on this stack.

## Workflow

- **Plan first** — Enter plan mode for any non-trivial task (3+ steps or architecture decisions). Iterate until the plan is solid before writing code.
- **Verify before done** — Run `dotnet build` and `dotnet test` after changes. Use `get_diagnostics` via MCP to catch warnings, and publish AOT to catch trim/AOT warnings. Ask: "Would a staff engineer approve this?"
- **Fix bugs autonomously** — When given a bug report, investigate and fix it without hand-holding. Check logs, errors, failing tests — then resolve them.
- **Stop and re-plan** — If implementation goes sideways, STOP and re-plan. Don't push through a broken approach.
- **Use subagents** — Offload research, exploration, and parallel analysis to subagents. One task per subagent for focused execution.
- **Learn from corrections** — After any correction, capture the pattern in memory so the same mistake never recurs.

## Anti-patterns

Do NOT generate code that:

- Uses MediatR or any reflection-based mediation — use source-generated `Mediator` (analyzer in the API project only); MediatR emits IL2026/IL3050 under AOT
- Uses EF Core or Dapper on the AOT path — use ADO.NET calling stored procedures (`{Entity}_{Verb}`, `CommandType.StoredProcedure`); EF Core's AOT support is incomplete and Dapper maps by reflection
- Wraps data access in a generic repository over an ORM — put repository interfaces in Domain, ADO.NET implementations in Infrastructure, sharing a scoped `UnitOfWork`
- Builds SQL text at runtime — every query/command calls a named stored procedure
- Discovers endpoints by assembly scanning (`app.MapEndpoints()`, `Assembly.GetTypes()`, `Activator.CreateInstance`) — register each `IEndpointRegistrar` explicitly in DI and loop them in Program.cs
- Defines endpoints inline in Program.cs — each feature gets its own `*Endpoints.cs` implementing `IEndpointRegistrar`
- Calls `JsonSerializer.Serialize<T>` without a source-generated context — register a `JsonSerializerContext` per boundary
- Uses `WebApplication.CreateBuilder` on an AOT service — use `CreateSlimBuilder`; never advertise an `https://` URL in launchSettings.json
- Injects a scoped service into a `Singleton`/`BackgroundService` — inject `IServiceScopeFactory` and create a scope per unit of work
- Dual-writes state and integration events — write the event to the outbox in the same SQL transaction; a background processor publishes afterwards
- Throws exceptions for expected failures (not found / validation / conflict) — return a `Result<T>` mapped to HTTP status
- Uses `DateTime.Now` — use `TimeProvider` injection instead
- Creates `new HttpClient()` — use `IHttpClientFactory`
- Uses `async void` — always return `Task`
- Blocks with `.Result` or `.Wait()` — await instead
- Uses `Results.Ok()` — use `TypedResults.Ok()` for OpenAPI
- Returns domain entities from endpoints — always map to response DTOs
- Uses an in-memory database or Testcontainers for tests — use `WebApplicationFactory` over handwritten in-memory fakes, and test hosted services / health checks directly
- Catches bare `Exception` — let the single `IExceptionHandler` at the boundary catch the genuinely unexpected
- Uses string interpolation in log messages — use structured logging templates
