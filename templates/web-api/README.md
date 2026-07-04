# Web API Template

## When to Use

Use this template when you're building:
- A REST API with ASP.NET Core Minimal APIs
- A backend service with HTTP endpoints
- A microservice in a distributed system

## How to Use

1. Copy `CLAUDE.md` into the root of your .NET Web API project
2. Replace `[ProjectName]` with your actual project name
3. Update the **Tech Stack** section to match your dependencies
4. Remove any skills references that don't apply to your project

## What's Included

This template configures Claude Code to build on the kit's reference stack — **Native-AOT Clean Architecture + tactical DDD + CQRS + Result pattern + ADO.NET/stored procedures + transactional outbox**:

- Split the solution into four layer projects (`.Domain`, `.Application`, `.Infrastructure`, `.Api`) with feature folders inside Application
- Publish Native AOT (`PublishAot`, `CreateSlimBuilder`) with zero runtime reflection
- Dispatch commands/queries via source-generated `Mediator` (analyzer in the API project only) — never MediatR
- Access data with ADO.NET + stored procedures behind repository interfaces in Domain and a scoped `UnitOfWork` — no EF Core, no Dapper
- Wire endpoints with explicit `IEndpointRegistrar` registrations looped in Program.cs — no assembly scanning
- Use the Result pattern for expected failures, mapped to HTTP status
- Publish integration events through a transactional outbox + CDC processor
- Serialize with a source-generated `JsonSerializerContext` per boundary
- Write integration tests with `WebApplicationFactory` over handwritten in-memory fakes, and test hosted services / health checks directly
- Document the API with OpenAPI + Scalar and log with Serilog configured in code

## Customization

### Simpler Fallback (Vertical Slice + EF Core)

If AOT is not a requirement and the domain is thin (short-lived MVP, CRUD-only, small team), a single-project Vertical Slice app with EF Core is the deliberate simpler fallback. Run the `architecture-advisor` skill to confirm the trade-off, then follow the `vertical-slice` and `ef-core` skills. Document why you deviated from the reference stack.

### Adding Authentication

Add the `authentication` skill reference and configure Entra ID JWT bearer, calling `.RequireAuthorization()` on every endpoint group.

### Adding Caching

Add `caching` to the skills list and configure `HybridCache` in your project.
