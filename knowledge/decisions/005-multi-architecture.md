# ADR-005: Single Reference Architecture (AOT Clean + DDD + CQRS)

## Status

Accepted (supersedes [ADR-001](001-vsa-default.md) and [ADR-003](003-ef-core-default-orm.md))

> **Note:** An earlier revision of this ADR framed dotnet-claude-kit as a neutral *multi-architecture advisor* that recommended the best fit among four co-equal patterns. That framing is superseded. The kit now standardizes on **one opinionated reference stack** and treats VSA + EF Core as an explicit simpler fallback — not a co-equal option.

## Context

ADR-001 made Vertical Slice Architecture the default; a later revision of this ADR broadened that to a neutral advisor across four architectures. Neither position matched how the kit is actually used. The kit's target is **long-lived .NET 10 services with cold-start, cost, and scale-to-zero constraints**, deployed to Azure Container Apps. For those services:

1. **Native AOT is a hard requirement, and it forces the rest of the stack.** `PublishAot=true` forbids runtime reflection, which rules out MediatR, EF Core, Dapper, Newtonsoft.Json, reflection-based configuration, and assembly-scanning endpoint discovery. A "pick any architecture" posture cannot honor that constraint.
2. **Neutral advice produced inconsistent code.** With four co-equal architectures, every skill hedged and cross-references drifted. One proven stack that every skill is written to fit produces consistent, high-quality generation.
3. **The domains the kit targets are non-trivial.** They benefit from layer boundaries, aggregate consistency boundaries, and explicit error values — the guardrails VSA deliberately omits.

## Decision

**dotnet-claude-kit standardizes on a single reference architecture for new long-lived .NET 10 services**, prescribed by the `architecture-advisor` skill:

> **Native-AOT Clean Architecture (four layer projects) + tactical DDD + CQRS via source-generated `Mediator` + Result pattern + ADO.NET/stored procedures + transactional outbox.**

The pillars (see `architecture-advisor` for the full statement):

| Pillar | Decision |
|---|---|
| Compilation | Native AOT — `PublishAot=true`, `CreateSlimBuilder`, zero runtime reflection |
| Structure | Four layer projects `.Domain ← .Application ← .Infrastructure ← .Api`; feature folders *inside* Application |
| Domain | Tactical DDD — aggregate roots, value objects, strongly-typed IDs, domain events |
| Mediation | Source-generated `Mediator` (analyzer in the API project only); never MediatR |
| Errors | `Result<T>` + `Error` factories; exceptions only for the genuinely unexpected |
| Data | ADO.NET + stored procedures; repo interfaces in Domain; scoped `UnitOfWork` |
| Endpoints | Explicit `IEndpointRegistrar` registrations; no assembly scanning |
| Messaging | Transactional outbox + CDC processor; never dual-write |

### The fallback (labelled, never the default)

VSA (single-project vertical slices) + EF Core `DbContext`-direct is the deliberate **simpler fallback** for short-lived MVPs, thin CRUD domains, and apps with **no AOT / cold-start requirement**. The `architecture-advisor` skill recommends it only when the signals genuinely all point low, and the `vertical-slice` and `ef-core` skills open with a prominent note that they are the fallback path, not the reference stack.

### The modular monolith and worker/Blazor archetypes

The modular monolith remains supported: each module internally uses this same AOT Clean + DDD stack, communicating across boundaries only via integration events or a shared contracts project. Worker services AOT-publish and follow the stack. Blazor Server's interactive render host is the one component that is not AOT-published, but everything behind it (Domain/Application/Infrastructure) still follows the stack.

## Consequences

### Positive

- **Consistency** — Every skill, template, and rule targets one stack, so generated code fits together and cross-references resolve cleanly.
- **AOT honored end-to-end** — The default satisfies the cold-start/cost constraints that motivate the kit; no skill can quietly reintroduce reflection.
- **Right guardrails for real domains** — Layer boundaries, aggregates, and Result values are present by default rather than bolted on later.
- **A clear, honest fallback** — Teams that genuinely don't need AOT get a documented simpler path instead of over-engineering.

### Negative

- **Higher baseline ceremony** — Four projects, repositories, and stored procedures are more up-front work than a single VSA project for trivial CRUD.
- **Learning curve** — Teams unfamiliar with AOT constraints, DDD, or ADO.NET must ramp up.
- **Less flexibility by design** — The kit no longer presents architectures as interchangeable.

### Mitigations

- The `architecture-advisor` skill states the stack, explains the reasoning, and defines exactly when to drop to the VSA + EF Core fallback.
- Reference-stack skills (`clean-architecture`, `ddd`, `messaging`, `error-handling`) carry the patterns end-to-end so the extra ceremony is copy-paste, not invention.
- The `vertical-slice` and `ef-core` skills are retained and clearly reframed as the fallback path, preventing accidental use of a superseded default.
