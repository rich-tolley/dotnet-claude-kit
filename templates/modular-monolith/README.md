# Modular Monolith Template

## When to Use

Use this template when you're building:

- A modular monolith with multiple bounded contexts deployed as a single unit
- An application that needs strict module boundaries but doesn't yet justify separate microservices
- A system where modules communicate through integration events rather than direct method calls
- A monolith designed for eventual extraction into microservices

## How to Use

1. Copy `CLAUDE.md` into the root of your .NET modular monolith project
2. Replace `[ProjectName]` with your actual project name
3. Replace `[Module]` references with your actual module names (e.g., Orders, Catalog, Identity)
4. Update the **Tech Stack** section to match your dependencies
5. Remove any skills references that don't apply to your project

## What's Included

This template configures Claude Code to apply the kit's reference stack — **Native-AOT Clean Architecture + tactical DDD + CQRS + Result pattern + ADO.NET/stored procedures + transactional outbox** — inside every module:

- Layer each module internally (`Domain`, `Application`, `Infrastructure`) with feature folders inside Application
- Enforce strict module boundaries — no direct cross-module references
- Publish the Host with Native AOT (`PublishAot`, `CreateSlimBuilder`), zero runtime reflection
- Dispatch intra-module commands/queries via source-generated `Mediator` (analyzer in the Host project only) — never MediatR
- Access data with ADO.NET + stored procedures behind repository interfaces in each module's Domain, using a scoped `UnitOfWork` per module — no EF Core, no Dapper
- Give each module its own schema and stored procedures — no shared tables
- Communicate across modules via integration events written to a transactional outbox and published by a CDC processor — never dual-write
- Wire endpoints with explicit `IEndpointRegistrar` registrations — no assembly scanning
- Keep the Shared project thin — only contracts and primitives
- Write tests with `WebApplicationFactory` over handwritten in-memory fakes, and test hosted services / DI graph directly

## Customization

### Simpler Fallback for a Module (Vertical Slice + EF Core)

If a specific module is a thin CRUD context with no AOT requirement, it can use the deliberate simpler fallback — Vertical Slice + EF Core — behind the same module boundary. Run the `architecture-advisor` skill to confirm the trade-off and follow the `vertical-slice` and `ef-core` skills. Document why that module deviates from the reference stack; the rest of the monolith stays on it.

### Adding Modules

When adding a new module:

1. Create the module's layer projects under `src/Modules/[NewModule]/` (`.Domain`, `.Application`, `.Infrastructure`)
2. Add feature folders (`Products/Commands/`, `Products/Queries/`) inside its Application layer
3. Create `[NewModule]Module.cs` with `Add[NewModule]Module` registering repositories, `UnitOfWork`, and `IEndpointRegistrar` groups
4. Author stored procedures and a schema owned by the module (`{Module}_{Entity}_{Verb}`)
5. Add integration event records to the Shared contracts project as needed
6. Create a corresponding test project under `tests/Modules/` with in-memory fakes

### Cross-Module Communication

The template defaults to a transactional outbox + CDC processor publishing integration events to a broker (e.g. Azure Service Bus). This guarantees at-least-once delivery without dual-writing. Consumers must be idempotent and rely on broker duplicate detection. If a broker library is introduced, verify it is AOT-safe — many messaging libraries rely on reflection and will emit trim/AOT warnings.

### Database Strategy

The template defaults to schema-per-module within a single SQL Server database. For stronger isolation, give each module its own database (change the module's connection string); this adds operational complexity but keeps the same repository/UnitOfWork pattern.
