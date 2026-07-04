# Vetted NuGet Package Recommendations

> Last updated: March 2026 -- .NET 10 / C# 14

Curated packages that dotnet-claude-kit recommends by default. Every entry includes rationale and guidance on when NOT to use it.

## CRITICAL: Always Use Latest Stable Versions

**Never rely on version numbers from training data or memory.** They are likely outdated. When adding a package:

1. **Preferred:** Run `dotnet add package <name>` without `--version` — NuGet resolves the latest stable automatically
2. **If specifying version:** Verify against NuGet.org or `dotnet package search <name>` first
3. **Microsoft packages for .NET 10:** Always use 10.x (e.g., `Microsoft.EntityFrameworkCore` 10.x, not 9.x)
4. **Third-party packages:** Use the latest stable release that targets .NET 10 / netstandard2.0+

The version ranges below (e.g., "13.x") indicate the **minimum recommended major version**, not the exact version to use. Always default to the latest stable release within that major.

---

## Web Framework

### ASP.NET Core (built-in)

- **Package:** `Microsoft.NET.Sdk.Web` (SDK, no extra NuGet needed)
- **Rationale:** First-party, minimal API and controller support, built-in OpenAPI via `AddOpenApi()`, endpoint filters, route groups, and native AOT compatibility. No third-party web framework competes in the .NET ecosystem.
- **When NOT to use:** If you are building a pure library, worker service, or console app that has no HTTP surface. Use `Microsoft.NET.Sdk` or `Microsoft.NET.Sdk.Worker` instead.

---

## Mediator / In-Process Messaging

### Mediator (Recommended Default — the reference-stack CQRS dispatcher)

- **Package:** `Mediator.Abstractions` + `Mediator.SourceGenerator` (3.x) — martinothamar
- **License:** MIT (free, no commercial restrictions)
- **Rationale:** Source-generated mediator that builds a static dispatch table at compile time — **no reflection, fully Native-AOT compatible**, and significantly faster than MediatR. This is the reference stack's CQRS mechanism: `ICommand`/`IQuery` + `ICommandHandler`/`IQueryHandler`, `IPipelineBehavior<T,R>`, `ISender`. Registration: `services.AddMediator()`. **Critical:** the `Mediator.SourceGenerator` analyzer goes in the **API project only** (referencing it from Application too generates a second `AddMediator()` and fails the build with CS0121). 5M+ NuGet downloads, actively maintained.
- **When NOT to use:** If you want the absolute simplest approach on a tiny fallback-path app, raw handler classes injected directly are fine. Do not reach for MediatR (reflection-based, IL2026/IL3050 under AOT, and now commercially licensed).

### Wolverine (Caveat: convention/reflection model — verify under AOT)

- **Package:** `WolverineFx` (3.x)
- **License:** MIT (free, no commercial restrictions)
- **Rationale:** Combines mediator + messaging in one library with a built-in outbox and saga support. **AOT caveat:** Wolverine discovers handlers by convention and generates/loads code at runtime; this reflection/runtime-codegen model is not aligned with the Native-AOT reference stack. Consider it only on the non-AOT fallback path, and validate an AOT publish before committing to it.
- **When NOT to use:** On the AOT reference stack — use source-generated `Mediator` for in-process CQRS and the transactional outbox + CDC processor for messaging. Also skip it if you only need a simple in-process mediator, or if your team prefers explicit interfaces over convention-based discovery.

### MediatR (Commercial License)

- **Package:** `MediatR` (13.x)
- **License:** RPL-1.5 + commercial dual license since v13. **Requires a paid license for most commercial use.** Previous versions (≤12.x) remain MIT but are unsupported.
- **Rationale:** The most widely adopted mediator in .NET with the largest community. Excellent pipeline behavior support. Consider only if your organization already has a MediatR commercial license.
- **When NOT to use:** For new projects — use `Mediator` (source-generated, MIT, faster) or Wolverine instead. The commercial license adds cost without technical advantage over the MIT alternatives.

---

## Validation

### FluentValidation

- **Package:** `FluentValidation` (12.x), `FluentValidation.DependencyInjectionExtensions`
- **Rationale:** Expressive, testable validation rules. Integrates cleanly with Mediator/MediatR pipeline behaviors. Keeps validation logic out of endpoint/controller code. Supports async rules for database-dependent validation.
- **When NOT to use:** For trivial DTOs where `System.ComponentModel.DataAnnotations` or minimal API binding validation is sufficient. If you are using Blazor EditForm with DataAnnotations and do not need server-side revalidation. If you want to minimize dependencies in a small microservice.

---

## Data Access

### Microsoft.Data.SqlClient — ADO.NET + Stored Procedures (Recommended Default)

- **Package:** `Microsoft.Data.SqlClient` (6.x)
- **Rationale:** The reference-stack data-access strategy. Direct `SqlCommand`/`SqlDataReader` with **zero runtime reflection**, so it is fully Native-AOT-compatible where EF Core and Dapper are not. Every query and command calls a stored procedure named `{Entity}_{Verb}` (`CommandType.StoredProcedure`) — never runtime-built SQL text. Rows map by column index in an aggregate's `Rehydrate(...)`. Repository *interfaces* live in the Domain; a scoped `UnitOfWork` owns the `SqlConnection`/`SqlTransaction` so the aggregate write and the outbox row commit atomically. See ADR-003 and the `architecture-advisor` skill.
- **When NOT to use:** On the non-AOT fallback path with a thin CRUD domain, where EF Core's productivity outweighs the AOT constraint — use EF Core instead.

### Entity Framework Core (Fallback Path — Not AOT)

- **Package:** `Microsoft.EntityFrameworkCore` (10.x), provider package (e.g., `Microsoft.EntityFrameworkCore.SqlServer`, `Npgsql.EntityFrameworkCore.PostgreSQL`)
- **Rationale:** First-party ORM with LINQ-to-SQL translation, migrations, change tracking, interceptors, and deep ASP.NET Core integration. Best productivity for the **simpler fallback path** (short-lived MVPs, thin CRUD domains with no AOT/cold-start requirement). See ADR-003 and the `ef-core` skill.
- **When NOT to use:** On the AOT reference stack — EF Core's AOT support is incomplete (model building and query translation lean on reflection). Use `Microsoft.Data.SqlClient` + stored procedures there. Also avoid for read-heavy reporting where raw SQL is simpler, and bulk insert/update (use `ExecuteUpdate`/`ExecuteDelete` or raw SQL).

---

## Logging & Observability

### Serilog

- **Package:** `Serilog.AspNetCore`, `Serilog.Sinks.Console`, plus sink packages as needed
- **Rationale:** The gold standard for structured logging in .NET. Rich sink ecosystem (Seq, Elasticsearch, Application Insights, file, console). Enrichers for correlation IDs, machine name, and more. `LogContext` for scoped properties.
- **When NOT to use:** If the built-in `Microsoft.Extensions.Logging` with a simple console/debug provider meets your needs (e.g., small CLI tools). If your organization mandates a specific logging framework.

### OpenTelemetry

- **Package:** `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Instrumentation.AspNetCore`, `OpenTelemetry.Instrumentation.Http`, `OpenTelemetry.Exporter.Otlp`
- **Rationale:** Vendor-neutral standard for distributed traces, metrics, and logs. First-class .NET support. Exports to Jaeger, Zipkin, Prometheus, Grafana, Azure Monitor, AWS X-Ray, and more. Essential for microservices and modular monoliths.
- **When NOT to use:** For a single small API where Serilog structured logs are sufficient. If your entire stack is Azure and you prefer Application Insights SDK directly (though OTel can export to App Insights too).

---

## Testing

### xUnit v3

- **Package:** `xunit.v3` (1.x)
- **Rationale:** The default test framework for .NET. v3 brings a new architecture with improved parallel execution, `IAsyncLifetime` improvements, and better diagnostics. Used by the .NET team itself.
- **When NOT to use:** If your team has an existing large NUnit or MSTest suite and migration cost outweighs benefits.

### WebApplicationFactory + Handwritten In-Memory Fakes (Recommended Default)

- **Package:** `Microsoft.AspNetCore.Mvc.Testing` (10.x) — `WebApplicationFactory<Program>`
- **Rationale:** The reference stack's testing strategy. Run the **real HTTP pipeline** (routing, middleware, serialization, DI wiring) in-process over **handwritten in-memory fakes** (`InMemoryProductRepository` enforcing real behaviour like SKU uniqueness, `FakeUnitOfWork` exposing `SaveCallCount`, `FakeOutboxRepository`). Runs in milliseconds — no database, no network — and catches wiring bugs unit tests miss. Because the stack uses ADO.NET + stored procedures, there is no ORM in-memory provider to lean on, so fakes are written by hand; the compiler keeps them in sync with the interfaces. **Key lesson:** a factory that swaps fakes (`RemoveAll<IHostedService>()`/`RemoveAll<IHealthCheck>()`) never exercises the real `BackgroundService`/`IHealthCheck`/DI graph — test those directly (build `AddInfrastructure()` with `validateScopes:true` and resolve `IHostedService`; construct health-check classes in isolation).
- **When NOT to use:** When you specifically need to verify real SQL/stored-proc behaviour — add a small number of Testcontainers-backed tests for that (below).

### Testcontainers (Fallback / Targeted DB Tests Only)

- **Package:** `Testcontainers` (4.x), plus module packages (e.g., `Testcontainers.MsSql`, `Testcontainers.PostgreSql`)
- **Rationale:** Spin up a real database or broker in Docker. On the reference stack, reserve this for a **thin layer of tests that must exercise real stored procedures / SQL**, not as the default integration-test mechanism (handwritten fakes + `WebApplicationFactory` cover the bulk). On the EF Core fallback path it is the way to test against a real provider rather than the EF in-memory provider.
- **When NOT to use:** As the default for every integration test — container startup latency and Docker dependency make it a poor fit for the fast, in-process fake-backed suite. In CI environments without Docker support.

### Verify

- **Package:** `Verify.Xunit` (or `Verify.NUnit`, `Verify.MSTest`)
- **Rationale:** Snapshot testing for complex objects, HTTP responses, and rendered output. Eliminates brittle assertion chains for large response payloads. Git-diffable `.verified.` files make reviewing changes easy.
- **When NOT to use:** For simple equality assertions where `Assert.Equal` is clearer. When the output changes frequently and snapshot maintenance becomes a burden.

### WireMock.Net

- **Package:** `WireMock.Net` (1.6.x)
- **Rationale:** HTTP mock server for integration tests. Simulate external API responses, latency, and failures. Useful for testing resilience policies and HTTP client behavior without hitting real services.
- **When NOT to use:** When a simple `DelegatingHandler` or `HttpMessageHandler` mock is sufficient. For testing internal service-to-service calls in the same process (use `WebApplicationFactory` instead).

### FakeTimeProvider

- **Package:** `Microsoft.Extensions.TimeProvider.Testing` (10.x)
- **Rationale:** Official test double for `TimeProvider`. Control time in tests: advance, freeze, set specific moments. Essential for testing time-dependent logic (expiration, scheduling, rate limiting).
- **When NOT to use:** When your code does not depend on time. When you are already using `TimeProvider` only in a trivial way that does not require manipulation in tests.

---

## Messaging / Event Bus

### Azure.Messaging.ServiceBus + Transactional Outbox (Recommended Default)

- **Package:** `Azure.Messaging.ServiceBus` (7.x), with a hand-written transactional outbox + CDC processor
- **Rationale:** The reference stack never dual-writes. Command handlers write the integration-event payload to `dbo.OutboxMessages` in the **same SQL transaction** as the domain change; a `BackgroundService` reads new rows via SQL Server Change Data Capture (checkpointed by LSN) and publishes to Service Bus behind a Polly resilience pipeline (timeout → circuit breaker → retry). The raw `Azure.Messaging.ServiceBus` client is AOT-friendly and gives full control over the publish path. At-least-once delivery + broker dedup + idempotent consumers cover re-delivery. See the `messaging` and `resilience` skills.
- **When NOT to use:** If a heavyweight bus abstraction (sagas, state machines) genuinely earns its keep on a non-AOT service — then weigh the libraries below against their AOT caveats.

### Wolverine (Fallback — AOT caveat)

- **Package:** `WolverineFx` (3.x), transport packages (e.g., `WolverineFx.RabbitMQ`, `WolverineFx.AzureServiceBus`)
- **License:** MIT (free, no commercial restrictions)
- **Rationale:** Message bus with a built-in outbox and saga support that doubles as an in-process mediator. **AOT caveat:** its convention-based handler discovery and runtime code generation are not aligned with the Native-AOT reference stack — treat it as a non-AOT fallback and validate an AOT publish first.
- **When NOT to use:** On the AOT reference stack (use the outbox + CDC + Service Bus approach above). For very simple queue consumption where the raw Service Bus client is sufficient.

### MassTransit (Fallback — Commercial License from v9, AOT caveat)

- **Package:** `MassTransit` (9.x), transport packages (e.g., `MassTransit.RabbitMQ`, `MassTransit.Azure.ServiceBus.Core`)
- **License:** **Commercial license required from v9** (released Q1 2026). v8 remains Apache 2.0 with security patches through end of 2026.
- **Rationale:** The most mature message bus abstraction for .NET — sagas, state machines, retry, dead-letter. **AOT caveat:** relies on runtime reflection and convention scanning, so it is not part of the AOT reference stack.
- **When NOT to use:** On the AOT reference stack. For new projects generally — prefer the outbox + CDC + Service Bus approach; reach for MassTransit only on a non-AOT service that already depends on its saga/state-machine features.

---

## Caching

### HybridCache (built-in)

- **Package:** `Microsoft.Extensions.Caching.Hybrid` (ships with .NET 10, GA)
- **Rationale:** Unified L1 (in-memory) + L2 (distributed) cache with stampede protection, tag-based invalidation, and automatic serialization. Replaces manual `IDistributedCache` patterns that are error-prone. See ADR-004.
- **When NOT to use:** If you only need simple in-memory caching with `IMemoryCache` and have no distributed cache. If you need fine-grained control over cache behavior that HybridCache does not expose.

### StackExchange.Redis

- **Package:** `StackExchange.Redis` (2.x), `Microsoft.Extensions.Caching.StackExchangeRedis`
- **Rationale:** The standard Redis client for .NET. Backs `IDistributedCache` and HybridCache L2. High performance, connection multiplexing, Lua scripting support.
- **When NOT to use:** If you are not using Redis. If your caching needs are purely in-memory.

---

## API Versioning

### Asp.Versioning

- **Package:** `Asp.Versioning.Http` (for minimal APIs), `Asp.Versioning.Mvc` (for controllers)
- **Rationale:** The official Microsoft-endorsed API versioning library (successor to `Microsoft.AspNetCore.Mvc.Versioning`). Supports URL segment, query string, header, and media type versioning. Integrates with OpenAPI document generation.
- **When NOT to use:** If your API is internal-only with a single consumer and versioning adds unnecessary complexity. If you prefer a manual URL prefix approach (e.g., `/api/v1/`, `/api/v2/`) without library support.

---

## Resilience

### Polly v8

- **Package:** `Microsoft.Extensions.Http.Resilience` (wraps Polly v8), or `Polly.Core` directly
- **Rationale:** The standard resilience library for .NET. v8 introduces resilience pipelines (replacing the older policy API). Built-in strategies: retry, circuit breaker, timeout, rate limiter, hedging. Integrates with `IHttpClientFactory` via `AddStandardResilienceHandler()`.
- **When NOT to use:** For internal service calls within the same process. If your only need is a simple retry that `Polly.Core` could handle without the full HTTP resilience stack. If you are using Wolverine or MassTransit, which have their own built-in retry and circuit breaker mechanisms.

---

## Docker / Containers

### Built-in .NET Container Support

- **Package:** `Microsoft.NET.Build.Containers` (included in .NET SDK 8+)
- **Rationale:** Publish container images directly with `dotnet publish` -- no Dockerfile needed. Produces optimized, non-root images. Supports `PublishProfile=DefaultContainer`, custom base images, and multi-arch builds.
- **When NOT to use:** When you need multi-stage builds with non-.NET build steps (e.g., npm for a SPA frontend). When you need precise Dockerfile control for compliance or security scanning tools that require a Dockerfile. When your CI pipeline already has a mature Dockerfile-based workflow.

---

## .NET Aspire

### .NET Aspire

- **Package:** `Aspire.AppHost`, `Aspire.ServiceDefaults`, plus component packages (e.g., `Aspire.Npgsql.EntityFrameworkCore.PostgreSQL`)
- **Rationale:** Orchestration, service discovery, health checks, and telemetry for cloud-native .NET apps. Dashboard for local development. Simplifies configuration of databases, caches, and message brokers. Generates deployment manifests.
- **When NOT to use:** For single-project applications with no external dependencies. If your deployment target does not support container orchestration. If you are deploying to a platform with its own service mesh and discovery (and Aspire adds duplication).

---

## DI Extras

### Scrutor (Fallback Only — Assembly Scanning Is AOT-Hostile)

- **Package:** `Scrutor` (5.x)
- **Rationale:** Assembly scanning and decoration for `Microsoft.Extensions.DependencyInjection` — register all implementations of an interface with one call. **AOT caveat:** the scanning is reflection-based (`Assembly.GetTypes()`) and is not compatible with the Native-AOT reference stack, which requires explicit compile-time registration. Use it only on the non-AOT fallback path.
- **When NOT to use:** On the AOT reference stack — register services explicitly instead. For small projects where explicit registration is clearer anyway, or with a full DI container (Autofac, Lamar) that already scans.

---

## HTTP Client Generation

### Refit

- **Package:** `Refit` (8.x), `Refit.HttpClientFactory`
- **Rationale:** Define HTTP clients as interfaces with attributes. Source-generated at compile time (no runtime reflection). Integrates with `IHttpClientFactory` for proper `HttpClient` lifecycle. Reduces boilerplate for typed HTTP clients.
- **When NOT to use:** For a single HTTP call where a manually configured `HttpClient` is simpler. If the external API provides its own official .NET SDK. If you need full control over request/response serialization that Refit's conventions do not support.
