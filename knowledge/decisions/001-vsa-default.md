# ADR-001: Vertical Slice Architecture as the Default

## Status

Superseded by [ADR-005: Single Reference Architecture (AOT Clean + DDD + CQRS)](005-multi-architecture.md)

> **Note:** This ADR originally made Vertical Slice Architecture (VSA) the hardcoded default for dotnet-claude-kit. That position no longer holds. The kit now standardizes on a single reference stack — **Native-AOT Clean Architecture + tactical DDD + CQRS (source-generated Mediator) + Result pattern + ADO.NET/stored procedures + transactional outbox** — in which layered projects, repository *interfaces* in the Domain, and a scoped `UnitOfWork` are **required**, not anti-patterns. VSA + EF Core is retained as an explicitly-labelled simpler fallback for short-lived / thin-domain / non-AOT apps. See ADR-005 and the `architecture-advisor` skill. This ADR is kept as a historical record of the earlier decision.

## Context

dotnet-claude-kit needed a default architectural pattern for structuring .NET applications. The candidates evaluated at the time were:

- **Clean Architecture (CA):** Organizes code into concentric layers (Domain, Application, Infrastructure, Presentation). Enforces dependency inversion via project references. Strong structural guardrails for complex domains.
- **Vertical Slice Architecture (VSA):** Organizes code by feature. Each feature is a self-contained slice containing its endpoint, handler, validation, data access, and DTOs.
- **N-Tier / Layered Architecture:** Traditional horizontal layering (Controller, Service, Repository, Data), common in legacy .NET.

The original evaluation weighted these criteria:

1. **Cognitive load for AI-assisted development.** Patterns that keep related code close together reduce the number of files Claude needs to load.
2. **Feature velocity.** How quickly a developer (or Claude) can add a feature end-to-end.
3. **Merge conflict frequency.** Feature-isolated files reduce conflicts in team settings.
4. **Suitability for modern .NET.** Minimal APIs, records, and primary constructors favor compact, co-located code.
5. **Escape hatches.** Whether the pattern can scale toward a modular monolith or Clean Architecture as the domain grows.

### Observations (as recorded at the time)

- **Vertical Slice Architecture** required 1–2 files per feature, kept related code together, and mapped naturally to minimal API endpoint groups and Mediator/Wolverine handlers.
- **Clean Architecture** required touching more projects and files per endpoint, but provided compiler-enforced boundaries and shone in complex domains with rich business logic and strict dependency inversion.
- **N-Tier** tended toward "God service" classes and tight inter-layer coupling.

## Decision (historical)

**At the time, Vertical Slice Architecture was chosen as the default architectural pattern.** Templates, skills, and examples used feature folders as the primary structure, with the handler approach (Mediator, Wolverine, or plain handler classes) left to the user.

```
Features/
  Orders/
    CreateOrder/
      CreateOrderEndpoint.cs
      CreateOrderHandler.cs
      CreateOrderRequest.cs
      CreateOrderValidator.cs
```

### Why this was superseded

Production experience showed that the kit's target — long-lived .NET 10 services with cold-start and cost constraints — is best served by a single, opinionated, AOT-first stack rather than a per-project structural choice. `PublishAot=true` forbids the runtime reflection that VSA-with-EF-Core leans on, and complex domains benefit from the layer boundaries and DDD building blocks that VSA deliberately omits. ADR-005 records the new position: one reference stack, with VSA + EF Core kept as a deliberate, clearly-labelled fallback rather than the default.

## Consequences

### Positive (of the original decision)

- Low context-window usage and fast feature delivery for simple CRUD.
- Few merge conflicts and a gentle learning curve.

### Negative (that motivated the supersession)

- VSA relies on team discipline rather than compiler-enforced boundaries, which does not scale to complex domains.
- The single-project, EF-Core-direct layout depends on runtime reflection and is not Native-AOT-publishable — a hard requirement for the kit's target services.

### Mitigations

- ADR-005 defines the current reference stack and the conditions under which VSA + EF Core is a legitimate fallback.
- The `architecture-advisor` skill recommends the reference stack by default and documents when to simplify.
- The `vertical-slice` and `ef-core` skills are retained and reframed as the fallback path.
