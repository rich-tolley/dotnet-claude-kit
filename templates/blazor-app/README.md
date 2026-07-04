# Blazor Application Template

## When to Use

Use this template when you're building:

- A Blazor Server application with interactive server-side rendering
- A line-of-business app, admin dashboard, or internal tool with a rich UI
- A Blazor app that mixes static SSR pages with selectively interactive components

Blazor Server is the reference UI archetype here: its components run server-side, so they can dispatch straight into the Application layer over the reference stack. For a Blazor WebAssembly / Auto front end, stand up the reference **Web API** (see the `web-api` template) as the backend and have the client call it over HTTP.

## How to Use

1. Copy `CLAUDE.md` into the root of your Blazor project
2. Replace `[ProjectName]` with your actual project name
3. Update the **Tech Stack** section to match your dependencies
4. Remove any skills references that don't apply to your project

## What's Included

This template configures Claude Code to apply the kit's reference stack — **Clean Architecture + tactical DDD + CQRS + Result pattern + ADO.NET/stored procedures + transactional outbox** — behind the Blazor Server render host:

- Split the solution into four layer projects (`.Domain`, `.Application`, `.Infrastructure`, `.Web`) with feature folders inside Application
- Treat the interactive render host as the one place `PublishAot` does not apply; keep everything behind it AOT-clean (`IsAotCompatible`/`IsTrimmable`)
- Organize components by feature under `Components/Pages/` and apply render modes at the component level
- Dispatch commands/queries from components through source-generated `Mediator` — never MediatR, and never data access in components
- Access data with ADO.NET + stored procedures behind repository interfaces in Domain and a scoped `UnitOfWork` — no EF Core, no Dapper
- Use the Result pattern for expected failures and `ErrorBoundary` for UI-level errors
- Publish integration events through a transactional outbox — never dual-write
- Authenticate with Entra ID / ASP.NET Core Identity
- Write component tests with bUnit and integration tests with `WebApplicationFactory` over handwritten in-memory fakes — no Testcontainers
- Log with Serilog configured in code

## Customization

### WebAssembly / Auto Front Ends

WASM and Auto components cannot run ADO.NET directly. Stand up the reference **Web API** (`web-api` template) as the backend, expose commands/queries as endpoints, and have the client call them via typed `HttpClient`. The four layers and the reference stack live in the API; the client is a thin UI over HTTP.

### Adding API Endpoints

If the Blazor Server app also exposes HTTP endpoints (e.g. for a WASM client or external callers), add the `minimal-api` skill and register `IEndpointRegistrar` groups in `Program.cs` alongside the Blazor host.

### Simpler Fallback (EF Core)

If the app is a thin, short-lived CRUD tool with no AOT or integration-event requirement, the deliberate simpler fallback is a Vertical Slice service layer with EF Core behind the components. Run the `architecture-advisor` skill to confirm the trade-off, follow the `vertical-slice` and `ef-core` skills, and document why you deviated.

### Adding Real-time Features

For app-specific SignalR hubs beyond Blazor's built-in circuit, add hub classes to a `Hubs/` folder and document the hub contracts in the architecture section.
