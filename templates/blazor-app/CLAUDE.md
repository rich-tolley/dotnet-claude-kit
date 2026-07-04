# [Project Name] — Blazor Application

> Copy this file into your project root and customize the sections below.

## Project Context

This is a .NET 10 Blazor Server application. It follows the kit's reference architecture — **Clean Architecture (four layers) + tactical DDD + CQRS via source-generated Mediator + Result pattern + ADO.NET/stored procedures + transactional outbox** (run the `architecture-advisor` skill for the rationale). Components are organized by feature; shared UI lives in a common folder. The interactive render host is the **one place `PublishAot` does not apply** — Blazor Server's SignalR circuit host is not Native-AOT-published. Everything behind the UI (Domain / Application / Infrastructure) still follows the reference stack in full: ADO.NET repositories, source-generated Mediator, Result pattern, and handwritten in-memory-fake tests.

## Tech Stack

- **.NET 10** / C# 14 (`LangVersion=preview`)
- **Blazor Server** — interactive server-side rendering over SignalR (the non-AOT UI archetype). `IsAotCompatible`/`IsTrimmable` still apply to Domain/Application/Infrastructure.
- **ASP.NET Core** — hosting, authentication, middleware
- **Source-generated `Mediator`** (martinothamar) — components dispatch commands/queries; handlers live in Application. Analyzer in the **web (composition-root) project only**.
- **ADO.NET + stored procedures** (`Microsoft.Data.SqlClient`) — repository interfaces in Domain, implementations in Infrastructure, scoped `UnitOfWork`
- **Result pattern** — `Result<T>` / `Error(Code, Message)`; map errors to UI state and error boundaries
- **Entra ID / ASP.NET Core Identity** — authentication and user management
- **Serilog** — configured in code
- **xUnit v3** + **bUnit** + **`WebApplicationFactory`** + handwritten in-memory fakes — component and integration testing (no Testcontainers, no EF in-memory provider)

## Architecture

Layer projects; dependencies point inward (`Domain ← Application ← Infrastructure ← Web`). The Blazor web project is the composition root and render host.

```
src/
  [ProjectName].Domain/         # Aggregates, value objects, repository INTERFACES. No packages.
  [ProjectName].Application/    # Commands/queries + handlers by feature. References Domain.
    Orders/
      Commands/CreateOrder.cs
      Queries/GetOrders.cs
  [ProjectName].Infrastructure/ # ADO.NET repos, UnitOfWork, outbox. References Application.
  [ProjectName].Web/            # Blazor Server host — components, DI, JsonSerializerContext.
    Components/
      Layout/
        MainLayout.razor
        NavMenu.razor
      Pages/
        Home.razor
        [Feature]/
          [FeaturePage].razor
      Shared/
        [ReusableComponent].razor
      _Imports.razor
      App.razor
      Routes.razor
    Program.cs
tests/
  [ProjectName].Tests/
    Components/[Component]Tests.cs   # bUnit
    Handlers/[Operation]Tests.cs     # Application handlers over fakes
    Fakes/                           # InMemory repo, FakeUnitOfWork, FakeOutboxRepository
```

### Component Organization

Components follow a feature-based folder structure under `Components/Pages/`. Each feature gets its own subfolder. Reusable UI elements live in `Components/Shared/`.

### Render Mode Strategy

Choose render modes at the component level, not globally, for maximum flexibility:

```razor
@* Static SSR by default — opt in to interactivity per component *@
@rendermode InteractiveServer
```

### Dispatch Pattern

Components dispatch commands/queries through `IMediator`; handlers in the Application layer orchestrate aggregates and call ADO.NET repositories. Components never touch data access directly:

```razor
@inject IMediator Mediator

@code {
    private IReadOnlyList<OrderSummary> _orders = [];

    protected override async Task OnInitializedAsync()
    {
        var result = await Mediator.Send(new GetOrdersQuery());
        if (result.IsSuccess) _orders = result.Value;
    }
}
```

```csharp
// Application/Orders/Queries/GetOrders.cs
public sealed record GetOrdersQuery : IQuery<Result<IReadOnlyList<OrderSummary>>>;

internal sealed class GetOrdersQueryHandler(IOrderReadRepository repo)
    : IQueryHandler<GetOrdersQuery, Result<IReadOnlyList<OrderSummary>>>
{
    public async ValueTask<Result<IReadOnlyList<OrderSummary>>> Handle(GetOrdersQuery query, CancellationToken ct)
    {
        // ADO.NET stored procedure → return DTOs, never load aggregates for reads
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
- **Component parameters** — Use `[Parameter]` for parent-to-child, `[CascadingParameter]` sparingly, prefer DI for shared state
- **One component per file** — Except tiny render fragments

### Razor Component Conventions

- Place `@code` blocks at the bottom of `.razor` files
- Keep `@code` blocks small — dispatch to Mediator; extract logic to code-behind (`.razor.cs`) when it exceeds ~30 lines
- Use `@inject` at the top of the file, one per line
- Prefer `EventCallback<T>` over `Action<T>` for component events

## Skills

Load these dotnet-claude-kit skills for context:

- `modern-csharp` — C# 14 language features and idioms
- `architecture-advisor` — Prescribes the reference stack behind the render host
- `clean-architecture` — Four-layer structure and dependency rules
- `ddd` — Aggregates, value objects, domain events
- `messaging` — Source-generated Mediator, transactional outbox
- `error-handling` — Result pattern, error boundaries
- `authentication` — Entra ID / ASP.NET Core Identity, authorization policies
- `testing` — xUnit v3, bUnit component testing, WebApplicationFactory, in-memory fakes
- `configuration` — Options pattern, secrets management
- `dependency-injection` — Service registration, scoped vs transient lifetimes
- `serilog` / `opentelemetry` — Structured logging and telemetry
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

# Run (development with hot reload)
dotnet watch --project src/[ProjectName].Web

# Run without hot reload
dotnet run --project src/[ProjectName].Web

# Run tests
dotnet test

# Run bUnit tests only
dotnet test --filter "Category=Component"

# Format check
dotnet format --verify-no-changes
```

> Schema changes are versioned SQL migration scripts (stored procedures + tables), applied by your migration runner — there is no `dotnet ef` step on this stack.

## Workflow

- **Plan first** — Enter plan mode for any non-trivial task (3+ steps or architecture decisions). Iterate until the plan is solid before writing code.
- **Verify before done** — Run `dotnet build` and `dotnet test` after changes. Use `get_diagnostics` via MCP to catch warnings. Ask: "Would a staff engineer approve this?"
- **Fix bugs autonomously** — When given a bug report, investigate and fix it without hand-holding. Check logs, errors, failing tests — then resolve them.
- **Stop and re-plan** — If implementation goes sideways, STOP and re-plan. Don't push through a broken approach.
- **Use subagents** — Offload research, exploration, and parallel analysis to subagents. One task per subagent for focused execution.
- **Learn from corrections** — After any correction, capture the pattern in memory so the same mistake never recurs.

## Anti-patterns

Do NOT generate code that:

- Uses MediatR or reflection-based mediation — use source-generated `Mediator` (analyzer in the web project only)
- Uses EF Core or Dapper for data access — use ADO.NET calling stored procedures behind repository interfaces in Domain, with a scoped `UnitOfWork`; EF Core's AOT story is incomplete and Dapper maps by reflection
- Injects data access (`DbContext`, repositories) into components directly — dispatch through `IMediator`; the render host is the UI layer, not the data layer
- Throws exceptions for expected failures — return a `Result<T>` and render error state / an `ErrorBoundary`
- Dual-writes state and integration events — write the event to the outbox in the same SQL transaction; a background processor publishes afterwards
- **Uses `DateTime.Now`** — Use `TimeProvider` injection instead
- **Creates `new HttpClient()`** — Use `IHttpClientFactory` or typed HTTP clients
- **Uses `async void`** — Always return `Task`; the sole exception is component lifecycle event handlers where the framework requires `async void`
- **Blocks with `.Result` or `.Wait()`** — Await instead
- **Uses `JSRuntime` for things CSS or Blazor can do natively** — Prefer CSS classes, `@bind`, `NavigationManager`, `FocusAsync()` over JS interop
- **Puts heavy logic in `OnInitializedAsync`** — Long-running operations block rendering; use streaming rendering with `[StreamRendering]` or load data progressively
- **Uses `StateHasChanged()` excessively** — The framework calls it automatically after event handlers and lifecycle methods; manual calls indicate a design problem
- **Stores large data in component state** — Use `PersistentComponentState` for prerendering or a dedicated state container service
- **Returns domain entities to the UI** — Always map to view models or DTOs
- **Uses `[CascadingParameter]` as a general state management solution** — Cascading values cause re-renders of the entire subtree; prefer scoped DI services
- **Uses an in-memory database or Testcontainers for tests** — Use bUnit for components and `WebApplicationFactory` over handwritten in-memory fakes; test hosted services / health checks directly
- **Catches bare `Exception`** — Use `ErrorBoundary` components for UI-level error handling and a single boundary handler for the genuinely unexpected
- **Uses string interpolation in log messages** — Use structured logging templates
