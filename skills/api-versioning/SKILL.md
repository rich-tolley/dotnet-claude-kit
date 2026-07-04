---
name: api-versioning
description: >
  API versioning for .NET 10 / C# 14 minimal APIs using Asp.Versioning with the
  built-in Microsoft.AspNetCore.OpenApi pipeline and Scalar UI (no Swashbuckle,
  no Swagger). Covers URL segment, header, and query string strategies,
  deprecation, per-version OpenAPI documents, a Scalar version selector, and
  Native-AOT-safe wiring with source-generated Mediator/CQRS and JSON.
  Load this skill when adding versioning to an API, evolving an API with breaking
  changes, wiring versioned OpenAPI docs, or when the user mentions "API version",
  "versioning", "v1/v2", "Asp.Versioning", "deprecation", "breaking change",
  "backward compatibility", "WithDocumentPerVersion", "version selector", or
  "versioned OpenAPI".
---

# API Versioning

## Core Principles

1. **Version from day one** — Adding versioning later is painful. Start with a version in the URL even if you only have v1.
2. **URL segment versioning is the default** — `/api/v1/orders` is the most discoverable and cache-friendly strategy.
3. **Never break existing versions** — Add a new version for breaking changes. Deprecate the old version with a sunset timeline.
4. **Version the API, not individual endpoints** — All endpoints in a version group share the same version number.
5. **Microsoft OpenAPI + Scalar, never Swashbuckle** — `Asp.Versioning.OpenApi` plugs into the built-in `Microsoft.AspNetCore.OpenApi` pipeline and produces one document per version. Scalar renders them. No Swagger, no Swashbuckle.
6. **AOT-safe at runtime** — Endpoints delegate to a source-generated Mediator (`ISender`) and serialize via a `JsonSerializerContext`. No runtime reflection on the hot path. OpenAPI *document generation* is the one reflection-bound step — keep it out of the AOT-published binary (build-time or dev-only). See **Native AOT** below.

## Packages

Minimal APIs need three versioning packages plus Scalar. Add without pinning a version so NuGet resolves the latest 10.x (`Asp.Versioning.OpenApi` may still be RC until it GAs on the .NET 10 servicing timeline):

```bash
dotnet add package Asp.Versioning.Http
dotnet add package Asp.Versioning.Mvc.ApiExplorer
dotnet add package Asp.Versioning.OpenApi
dotnet add package Scalar.AspNetCore
```

`Microsoft.AspNetCore.OpenApi` ships with the `Microsoft.NET.Sdk.Web` SDK — no separate reference. For controllers, swap `Asp.Versioning.Http` for `Asp.Versioning.Mvc`.

## Patterns

### Setup (.NET 10 built-in OpenAPI)

`AddApiExplorer()` is **required** for the OpenAPI documents to be versioned. Call `.AddOpenApi()` from the `Asp.Versioning` namespace (not `Microsoft.AspNetCore.Builder`) so the versioning pipeline owns the document.

```csharp
using Asp.Versioning;

builder.Services.AddApiVersioning(options =>
    {
        options.DefaultApiVersion = new ApiVersion(1, 0);
        options.AssumeDefaultVersionWhenUnspecified = true;
        options.ReportApiVersions = true;
        options.ApiVersionReader = new UrlSegmentApiVersionReader();
    })
    .AddApiExplorer(options =>
    {
        options.GroupNameFormat = "'v'VVV";       // v1, v2, v1.1
        options.SubstituteApiVersionInUrl = true; // replaces {version} in routes
    })
    .AddOpenApi(options => options.Document.AddScalarTransformers());
```

### Versioned Endpoint Groups (Recommended)

Use `NewVersionedApi()` + `HasApiVersion()` on route groups. Handlers stay thin and dispatch through the source-generated Mediator.

```csharp
var orders = app.NewVersionedApi("Orders");

var ordersV1 = orders.MapGroup("/api/v{version:apiVersion}/orders")
    .HasApiVersion(new ApiVersion(1, 0))
    .WithTags("Orders");

var ordersV2 = orders.MapGroup("/api/v{version:apiVersion}/orders")
    .HasApiVersion(new ApiVersion(2, 0))
    .WithTags("Orders");

ordersV1.MapOrderEndpointsV1();
ordersV2.MapOrderEndpointsV2();
```

### Per-Version OpenAPI Documents

`WithDocumentPerVersion()` enumerates the API version descriptions and serves one document per version at `/openapi/v1.json`, `/openapi/v2.json`, etc. No per-version `AddOpenApi("v1")` calls needed — no shared operation IDs or duplicated schemas leak across documents.

```csharp
app.MapOpenApi().WithDocumentPerVersion();
```

### Scalar with a Version Selector

Register each version as a Scalar document so the UI shows a dropdown. `DescribeApiVersions()` returns the descriptions; mark the newest as the default.

```csharp
using Scalar.AspNetCore;

app.MapScalarApiReference(options =>
{
    var descriptions = app.DescribeApiVersions();

    for (var i = 0; i < descriptions.Count; i++)
    {
        var description = descriptions[i];
        var isDefault = i == descriptions.Count - 1; // newest version selected first
        options.AddDocument(description.GroupName, description.GroupName, isDefault: isDefault);
    }

    options.WithTitle("Orders API").WithProxy(null);
});
```

Guard both endpoints in production (see the `scalar` skill): `app.MapOpenApi().RequireAuthorization("ApiDocs")` and the same on `MapScalarApiReference()`.

### Version-Specific Handlers (CQRS / Mediator)

Each version maps its own response shape from a shared query/command. The handler is version-agnostic; only the projection differs.

```csharp
public static class OrderEndpointsV1
{
    public static RouteGroupBuilder MapOrderEndpointsV1(this RouteGroupBuilder group)
    {
        group.MapGet("/{id:guid}", GetOrderV1).WithName("GetOrderV1");
        return group;
    }

    // TypedResults drive the OpenAPI schema; ISender is the source-generated Mediator
    private static async Task<Results<Ok<OrderResponseV1>, NotFound>> GetOrderV1(
        Guid id, ISender sender, CancellationToken ct)
    {
        var result = await sender.Send(new GetOrder.Query(id), ct);
        return result.IsSuccess
            ? TypedResults.Ok(result.Value.ToV1())
            : TypedResults.NotFound();
    }
}

public static class OrderEndpointsV2
{
    public static RouteGroupBuilder MapOrderEndpointsV2(this RouteGroupBuilder group)
    {
        group.MapGet("/{id:guid}", GetOrderV2).WithName("GetOrderV2");
        return group;
    }

    private static async Task<Results<Ok<OrderResponseV2>, NotFound>> GetOrderV2(
        Guid id, ISender sender, CancellationToken ct)
    {
        var result = await sender.Send(new GetOrder.Query(id), ct);
        return result.IsSuccess
            ? TypedResults.Ok(result.Value.ToV2())  // V2 adds fields
            : TypedResults.NotFound();
    }
}
```

### Native AOT

The request pipeline is AOT-clean when three things are source-generated, not reflected:

```csharp
// 1. Source-generated Mediator (Mediator.SourceGenerator) — zero runtime reflection
builder.Services.AddMediator();

// 2. Source-generated JSON — register a context for every versioned DTO
[JsonSerializable(typeof(OrderResponseV1))]
[JsonSerializable(typeof(OrderResponseV2))]
internal sealed partial class ApiJsonContext : JsonSerializerContext;

builder.Services.ConfigureHttpJsonOptions(o =>
    o.SerializerOptions.TypeInfoResolverChain.Insert(0, ApiJsonContext.Default));
```

The Request Delegate Generator (RDG, on by default in AOT web projects) source-generates the endpoint delegates, so `MapGet`/`MapPost` need no reflection.

**Caveat — OpenAPI generation is not yet AOT-compatible.** `Asp.Versioning.Mvc.ApiExplorer` builds the document via reflection, so it cannot run inside a `PublishAot=true` binary. Keep documentation off the AOT hot path one of two ways:

```xml
<!-- Preferred: emit the versioned docs at build time, ship them as static JSON -->
<PackageReference Include="Microsoft.Extensions.ApiDescription.Server" Version="*" />
<PropertyGroup>
    <OpenApiDocumentsDirectory>./openapi</OpenApiDocumentsDirectory>
</PropertyGroup>
```

Or gate `MapOpenApi()` / `MapScalarApiReference()` behind `IsDevelopment()` (a JIT build) and publish production as AOT without the doc UI. Either way the AOT-published API serves traffic with no reflection.

### Deprecating a Version

```csharp
var ordersV1 = orders.MapGroup("/api/v{version:apiVersion}/orders")
    .HasDeprecatedApiVersion(new ApiVersion(1, 0));
// Response header: api-deprecated-versions: 1.0
```

### Header Versioning (Alternative)

```csharp
options.ApiVersionReader = new HeaderApiVersionReader("X-Api-Version");
// Client sends: X-Api-Version: 2.0
```

## Anti-patterns

### Don't Use Swashbuckle or Swagger

```csharp
// BAD — removed from .NET templates, and its versioned-doc filters are reflection-heavy
builder.Services.AddSwaggerGen();
app.UseSwaggerUI();

// GOOD — built-in OpenAPI pipeline + Scalar
builder.Services.AddApiVersioning().AddApiExplorer().AddOpenApi();
app.MapOpenApi().WithDocumentPerVersion();
app.MapScalarApiReference();
```

### Don't Ship a Reflection-Based Mediator in an AOT Build

```csharp
// BAD — MediatR resolves handlers by reflection/assembly scanning; breaks under Native AOT
builder.Services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(asm));

// GOOD — source-generated, compile-time handler resolution, AOT-safe
builder.Services.AddMediator();
```

### Don't Version Individual Endpoints

```csharp
// BAD — inconsistent versioning within a group
app.MapGet("/api/v1/orders", ListOrdersV1);
app.MapGet("/api/v2/orders/{id}", GetOrderV2);

// GOOD — version the whole group via HasApiVersion
var orders = app.NewVersionedApi("Orders");
orders.MapGroup("/api/v{version:apiVersion}/orders").HasApiVersion(new ApiVersion(1, 0)).MapOrderEndpointsV1();
orders.MapGroup("/api/v{version:apiVersion}/orders").HasApiVersion(new ApiVersion(2, 0)).MapOrderEndpointsV2();
```

### Don't Use Query String Versioning as Default

```csharp
// BAD for REST APIs — version hidden in query string, not cache-friendly
GET /api/orders?api-version=2.0

// GOOD — version in URL, discoverable and cacheable
GET /api/v2/orders
```

## Decision Guide

| Scenario | Recommendation |
|----------|---------------|
| New public API | URL segment versioning from day one |
| Internal API between services | Header versioning (cleaner URLs) |
| Breaking response shape change | New version |
| Adding new optional fields | Same version (backwards compatible) |
| Deprecating a version | `HasDeprecatedApiVersion` + sunset date + migration doc |
| Versioned OpenAPI docs | `AddApiExplorer` + `AddOpenApi` + `MapOpenApi().WithDocumentPerVersion()` |
| Version dropdown in UI | Scalar `AddDocument` per `DescribeApiVersions()` entry, newest `isDefault` |
| Documentation UI | Scalar (`MapScalarApiReference`) — never Swashbuckle/Swagger |
| Native AOT publish | Source-gen Mediator + JSON context; generate docs at build time or dev-only |
| Endpoint dispatch | Thin handler → `ISender.Send` (source-generated Mediator) |

## Related

- `openapi` — built-in `Microsoft.AspNetCore.OpenApi`, transformers, security schemes
- `scalar` — Scalar UI configuration, themes, auth prefill, production guard
- `minimal-api` — endpoint groups, `TypedResults`, explicit `IEndpointRegistrar` registration
- `messaging` — source-generated Mediator (CQRS) setup and pipeline behaviors
