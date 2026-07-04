---
name: scaffold
description: >
  Architecture-aware feature scaffolding for .NET 10 projects. Defaults to the
  reference stack (Native-AOT Clean Architecture four layers + source-generated
  Mediator + ADO.NET/stored procedures + IEndpointRegistrar) and generates
  complete feature slices with all required parts: endpoint, command/query
  handler, validator, DTOs, repository + stored-proc call, and integration
  tests over in-memory fakes — with the completeness checklist and
  per-architecture code templates every generated feature must satisfy.
  Use when: "scaffold", "create feature", "add feature", "new endpoint",
  "generate", "add entity", "scaffold a module", "add module", or when
  customizing generation templates or defining what a complete feature slice
  includes.
---

# /scaffold — Architecture-Aware Feature Scaffolding

## What

Generates a complete feature with all required files based on the project's
architecture. Never generates half a feature — every scaffold includes the
endpoint, handler, validation, DTOs, repository + stored-proc call, and at
least one integration test as a single unit, written in modern C# 14 (primary
constructors, collection expressions, records, sealed handlers, TypedResults).

The **reference-stack shape is the default**: Native-AOT Clean Architecture
four layers, source-generated Mediator, ADO.NET/stored procedures, explicit
`IEndpointRegistrar`. Supported architectures (file placement maps and code
shape templates live in `references/architecture-patterns.md`):

- **Clean Architecture + DDD (reference stack, DEFAULT)** — four layer projects (`.Domain ← .Application ← .Infrastructure ← .Api`), aggregates, value objects, domain events, ADO.NET repositories, source-gen Mediator
- **Modular Monolith** — self-contained modules, each internally using the reference stack; cross-module comms via integration events
- **Vertical Slice Architecture (VSA) — simpler fallback** — single-file features in `Features/` with EF Core `DbContext`-direct; only when the project explicitly took the fallback path

## When

- "Scaffold a [feature name]", "create an endpoint for", "add a feature"
- "Generate CRUD for", "add entity", "new module", "scaffold a module"
- Starting a new feature after `/plan` has produced an approved plan
- Customizing generation templates or defining what a complete slice includes
- Any time the user wants a complete, working feature skeleton

## How

### Step 1: Detect Architecture

Use the `architecture-advisor` skill to determine the project's architecture:
- Examine folder structure, project references, and existing patterns
- If this is a greenfield feature with no established shape, default to the reference stack (Clean Architecture + DDD, AOT)
- If architecture is ambiguous in an existing codebase, ask the user rather than guessing
- Load the matching architecture skill (clean-architecture, ddd; vertical-slice only if the project took the fallback path)

### Step 2: Clarify Scope

Confirm with the user before generating (skip anything the plan already answers):
1. Feature/entity name and operations needed — full CRUD or a subset?
2. Key fields and invariants for any new entity
3. Module placement (Modular Monolith only) — existing module or new one?

### Step 3: Learn Conventions

Use the `convention-learner` skill and MCP tools to check:
- Naming patterns (`*Handler`, `*Service`, `*Endpoint`, `*Command`, `*Query`)
- Folder structure, file organization, access modifiers, sealed conventions
- Existing validation approach (FluentValidation, data annotations, manual)
- Test project structure and naming (`*Tests`, `*IntegrationTests`)

Match what exists. Do not impose new conventions on an established codebase.

### Step 4: Generate All Layers

Generate every file the architecture requires, following the templates in
`references/architecture-patterns.md`:

- **Clean Architecture + DDD (default)** — read the CA and DDD sections: aggregate with invariants and domain events in Domain, source-gen Mediator command/handler in Application, ADO.NET repository + stored-proc call in Infrastructure, `IEndpointRegistrar` in Api
- **Modular Monolith** — read the Modular Monolith section: module registration, per-module repositories, integration events
- **VSA (fallback only)** — read the VSA section: single-file feature + endpoint group + EF config + tests

The reference also covers the shared shapes every architecture reuses
(endpoint registrar, validator, aggregate + repository/stored-proc pair,
test fixture over in-memory fakes) and the anti-patterns to avoid.

### Step 5: Completeness Checklist (MANDATORY)

Every scaffolded feature MUST include ALL nine items. Do not skip any:

- [ ] **Endpoint** — `IEndpointRegistrar` file with a route group, registered explicitly in DI (no assembly scanning, never wired inline in Program.cs)
- [ ] **Handler** — `sealed`, primary constructor, one per operation (source-gen Mediator `ICommandHandler`/`IQueryHandler`, `ValueTask`)
- [ ] **Validator** — FluentValidation rules with meaning (ranges, required, max lengths), wired via `.AddEndpointFilter<ValidationFilter<T>>()` on mutating endpoints
- [ ] **DTOs** — records shaped for the consumer, never 1:1 entity mirrors
- [ ] **Data access** — repository interface in Domain + ADO.NET/stored-proc implementation in Infrastructure; command repos share the scoped `UnitOfWork`. *(Fallback stack only: `IEntityTypeConfiguration<T>` with no data annotations on entities.)*
- [ ] **Integration tests** — `WebApplicationFactory` over handwritten in-memory fakes, DI replacement via `services.RemoveAll<IProductRepository>()` / `RemoveAll<IUnitOfWork>()`
- [ ] **OpenAPI metadata** — `.WithName()`, `.WithSummary()`, `.Produces<T>()`, `.ProducesValidationProblem()`, `.ProducesProblem(404)`
- [ ] **CancellationToken** — on every async method and passed to every async call
- [ ] **Result pattern** — handlers return `Result<T>`; endpoints map success → TypedResults, failure → `ToProblemDetails()`

Also verify supporting infrastructure — scaffold it if missing: list endpoints
get bounded pagination (`page`/`pageSize`, max 50), Program.cs has
`app.UseExceptionHandler()`, and appsettings.json has a connection string.

### Step 6: Verify

Prove the scaffold works before reporting done:

```bash
dotnet build --no-restore
dotnet test --no-build --filter "FullyQualifiedName~{FeatureName}"
```

If the build or tests fail, fix and re-run before presenting results.

## Example

```
User: /scaffold a Product Catalog feature with CRUD operations

Claude: Detected architecture: Clean Architecture + DDD (reference stack, AOT)

Created files:
  src/MyApp.Domain/Products/Product.cs                     -- Aggregate root + value objects + domain event
  src/MyApp.Domain/Products/IProductRepository.cs          -- Repository interface (Domain)
  src/MyApp.Application/Products/Commands/CreateProduct.cs  -- ICommand + handler + validator
  src/MyApp.Application/Products/Queries/GetProduct.cs      -- IQuery + handler + DTO
  src/MyApp.Application/Products/Queries/ListProducts.cs    -- Paginated query + handler
  src/MyApp.Infrastructure/Products/ProductRepository.cs    -- ADO.NET + Product_* stored procs, shares UnitOfWork
  src/MyApp.Api/Endpoints/ProductEndpoints.cs               -- IEndpointRegistrar, OpenAPI metadata
  tests/MyApp.Tests/Products/CreateProductTests.cs          -- WebApplicationFactory over in-memory fakes
  tests/MyApp.Tests/Products/GetProductTests.cs

Checklist: 9/9 | Build: PASS (AOT analyzers clean) | Tests: PASS

All files follow the reference stack (source-gen Mediator, sealed handlers,
primary constructors, TypedResults, Result pattern, zero runtime reflection).
```

## Related

- `dotnet-init` — Initialize the project and CLAUDE.md before scaffolding features
- `architecture-advisor` — The reference stack the default scaffold shape follows
- `clean-architecture` — Layering rules behind the CA scaffold
- `ddd` — Aggregate and domain-event patterns behind the DDD scaffold
- `vertical-slice` — The VSA patterns the fallback scaffold follows
- `project-structure` — Where files belong in each architecture
