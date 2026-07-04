---
name: dotnet-init
description: >
  Interactive project initialization. Detects project type, asks architecture
  questions, and generates a customized CLAUDE.md — no manual template copying.
---

# /dotnet-init

## What

Interactively initializes a .NET project for use with dotnet-claude-kit. Detects the project type, asks targeted questions about architecture and tech stack, then generates a fully customized `CLAUDE.md` in the project root.

**No manual template copying required.**

## When

- Starting a new .NET project with Claude Code
- Adding dotnet-claude-kit to an existing project
- "init project", "setup project", "generate CLAUDE.md", "configure for dotnet-claude-kit"

## How

### Step 1: Detect or Ask Project Type

Analyze the current directory to determine if this is an existing or greenfield project:

```
→ Look for .slnx / .sln files
→ If found, scan .csproj files for SDK type:
  - Microsoft.NET.Sdk.Web → web-api or blazor-app
  - Microsoft.NET.Sdk.Worker → worker-service
  - Microsoft.NET.Sdk → class-library
  - Multiple projects with inter-module references → modular-monolith
  - If ambiguous, ask the user

→ If NO solution/project found (greenfield):
  - Ask: "What are you building?"
    - REST API / microservice → web-api
    - Blazor application → blazor-app
    - Background worker / queue processor → worker-service
    - NuGet package / shared library → class-library
    - Multi-module system → modular-monolith
  - Ask: "Project name?"
  - Scaffold the solution structure:
    - dotnet new sln -n ProjectName
    - dotnet new web-api/worker/classlib as appropriate
    - Set up Directory.Build.props with .NET 10 defaults
    - Create src/ and tests/ folder structure
```

### Step 2: Architecture Questionnaire

Load the `architecture-advisor` skill and ask targeted questions:

1. **Domain complexity** — CRUD-heavy, moderate business rules, or rich domain?
2. **Team size** — Solo, small team, or large team?
3. **Module boundaries** — Single deployable or multiple bounded contexts?
4. **Cold-start / AOT** — Does this need Native AOT (scale-to-zero, sub-100ms cold start, low memory)?
5. **Existing patterns** — (existing projects only) Detect conventions via `convention-learner` skill

→ **Default recommendation: Native-AOT Clean Architecture (four layers) + tactical DDD**
  — the kit's reference stack. Recommend VSA + EF Core **only** when the user
  explicitly chooses the simpler fallback (thin CRUD, short-lived MVP, no AOT
  requirement). Give the rationale either way.

### Step 3: Tech Stack Selection

Ask about specific technology choices (reference-stack defaults in bold):

- **Native AOT**: **Yes — `PublishAot=true`, `CreateSlimBuilder`, zero runtime reflection** (default), or No (fallback stack)
- **Data-access style**: **ADO.NET + stored procedures** (default, AOT-safe) or EF Core `DbContext`-direct (fallback only; EF AOT support is incomplete)
- **Serialization**: **Source-generated `System.Text.Json` (`JsonSerializerContext` per boundary)** — never reflection-based `JsonSerializer.Serialize<T>` under AOT
- **Database**: SQL Server (default — `Microsoft.Data.SqlClient`), PostgreSQL, SQLite, or none yet
- **Auth**: **Entra ID JWT Bearer** (default), OIDC, Cookie, or none yet
- **Caching**: HybridCache, Redis, or none yet
- **Messaging**: Transactional outbox + CDC → Service Bus (default). Flag **Wolverine / MassTransit as non-AOT** (reflection-based) — only for the fallback stack
- **Testing**: Confirm **xUnit v3 + handwritten in-memory fakes + `WebApplicationFactory`** (not Testcontainers; real DB only on the EF fallback path)

### Step 4: Generate CLAUDE.md

Load the appropriate template from `templates/` as a base, then customize:

- Replace `[ProjectName]` with the actual project/solution name
- Set the chosen architecture
- Configure the tech stack section
- For existing projects: add project-specific conventions detected in Step 2
- For greenfield: add recommended conventions based on architecture choice
- Write to `./CLAUDE.md`

### Step 5: Verify Setup

```
→ Confirm .mcp.json exists or create it (for Roslyn MCP server)
→ For existing projects:
  - Verify the solution file is discoverable
  - Run a quick health check to establish baseline
  - Report: "Project initialized. Run /health-check to see your baseline."
→ For greenfield projects:
  - Verify dotnet build succeeds on the scaffolded solution
  - Report: "Project created. Run /scaffold to add your first feature."
```

**Skills invoked:** `project-setup`, `architecture-advisor`, `convention-learner`
**Agent:** `dotnet-architect`

## Example — Existing Project

```
User: /dotnet-init

Claude: Detected:
  - Solution: MyApp.slnx (4 projects — Domain/Application/Infrastructure/Api)
  - SDK: Microsoft.NET.Sdk.Web → Web API
  - Database: SQL Server (from connection string)
  - Auth: Entra ID JWT (from appsettings)

  1. Domain complexity? [CRUD-heavy / Moderate / Rich domain]
  > Moderate

  2. Team size? [Solo / Small / Large]
  > Small

  3. Native AOT / cold-start requirement? [Yes / No]
  > Yes

  Recommendation: Native-AOT Clean Architecture (four layers) + tactical DDD
    — data access via ADO.NET + stored procedures, source-gen Mediator,
      IEndpointRegistrar, transactional outbox.
  Generated: ./CLAUDE.md (MyApp + AOT Clean+DDD + SQL Server + Entra ID)
  Run /health-check to see your baseline.
```

## Example — Greenfield Project

```
User: /dotnet-init

Claude: No .sln or .csproj found. Let's set up a new project.

  1. What are you building? [REST API / Blazor / Worker / Library / Modular Monolith]
  > REST API

  2. Project name?
  > OrderService

  3. Domain complexity? [CRUD-heavy / Moderate / Rich domain]
  > Rich domain

  4. Native AOT / cold-start requirement? [Yes / No]
  > Yes

  Recommendation: Native-AOT Clean Architecture (four layers) + tactical DDD
    (data access: ADO.NET + stored procedures; source-gen Mediator; outbox)

  Creating solution...
  → dotnet new sln -n OrderService
  → dotnet new classlib -n OrderService.Domain         -o src/OrderService.Domain
  → dotnet new classlib -n OrderService.Application     -o src/OrderService.Application
  → dotnet new classlib -n OrderService.Infrastructure  -o src/OrderService.Infrastructure
  → dotnet new web      -n OrderService.Api             -o src/OrderService.Api   (CreateSlimBuilder, PublishAot)
  → dotnet new xunit    -n OrderService.Tests           -o tests/OrderService.Tests
  → Directory.Build.props with .NET 10 + AOT defaults (IsAotCompatible, IsTrimmable, LangVersion=preview)
  → Generated: ./CLAUDE.md (OrderService + AOT Clean+DDD + scaffold-ready)

  Run /scaffold to add your first feature.
```

## Related

- `/plan` — Plan before building features
- `/health-check` — Assess project health after init
- `/scaffold` — Scaffold features using the chosen architecture
