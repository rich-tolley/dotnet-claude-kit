---
name: project-structure
description: >
  .NET solution and project structure conventions. Covers .slnx format,
  Directory.Build.props, Directory.Packages.props for central package management,
  global usings, and naming conventions.
  Load this skill when setting up a new solution, adding projects, configuring
  build properties, or when the user mentions "solution structure", ".slnx",
  "Directory.Build.props", "central package management", "Directory.Packages.props",
  "global usings", ".editorconfig", "project layout", or "naming conventions".
---

# Project Structure

## Core Principles

1. **Four layer projects by default** — A new service splits into `.Domain`, `.Application`, `.Infrastructure`, and `.Api`, referencing inward (`Domain ← Application ← Infrastructure ← Api`). Feature folders live **inside** `.Application`, never as a top-level `Features/` folder under `.Api`. This is the reference stack (see `clean-architecture` / `architecture-advisor`), independent of team size.
2. **Central package management** — Use `Directory.Packages.props` to manage NuGet versions in one place. No version numbers in individual `.csproj` files.
3. **Shared build properties** — Use `Directory.Build.props` for common settings (target framework, `LangVersion`, nullable, AOT flags). Don't repeat in every project.
4. **.slnx for solutions** — The new XML-based solution format is cleaner and more merge-friendly than the legacy `.sln`.
5. **src/tests separation** — Source projects in `src/`, test projects in `tests/`. Clear boundary.

## Patterns

### Solution Layout

```
MyApp/
├── MyApp.slnx                       # Solution file (.slnx)
├── Directory.Build.props             # Shared MSBuild properties (incl. AOT flags)
├── Directory.Packages.props          # Central package management
├── .editorconfig                     # Code style rules
├── global.json                       # SDK version pinning
├── src/
│   ├── MyApp.Domain/                 # Aggregates, value objects, repo interfaces — no NuGet refs
│   │   └── MyApp.Domain.csproj
│   ├── MyApp.Application/            # Commands/queries, handlers, abstractions
│   │   ├── MyApp.Application.csproj
│   │   └── Products/                 # Feature folders live HERE, inside Application
│   │       ├── Commands/
│   │       └── Queries/
│   ├── MyApp.Infrastructure/         # ADO.NET repos, UnitOfWork, Service Bus, config
│   │   └── MyApp.Infrastructure.csproj
│   └── MyApp.Api/                    # Composition root: Program.cs, endpoints, DI (AOT-published)
│       ├── MyApp.Api.csproj
│       └── Endpoints/
└── tests/
    └── MyApp.Api.Tests/
        └── MyApp.Api.Tests.csproj
```

### Directory.Build.props

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>preview</LangVersion>            <!-- C# 14 -->
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <!-- Every project is AOT-clean; the API adds PublishAot in its own .csproj -->
    <IsAotCompatible>true</IsAotCompatible>
    <IsTrimmable>true</IsTrimmable>
  </PropertyGroup>
</Project>
```

### Directory.Packages.props (Central Package Management)

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>

  <ItemGroup>
    <!-- Versions below are illustrative — resolve the current stable versions
         with `dotnet add package <name>` (no --version flag); see the packages rule -->
    <!-- CQRS (source-generated, AOT-safe) -->
    <PackageVersion Include="Mediator.Abstractions" Version="3.0.0" />
    <PackageVersion Include="Mediator.SourceGenerator" Version="3.0.0" />

    <!-- Data — ADO.NET, no ORM (EF Core AOT support is incomplete) -->
    <PackageVersion Include="Microsoft.Data.SqlClient" Version="6.0.0" />

    <!-- API surface -->
    <PackageVersion Include="Microsoft.AspNetCore.OpenApi" Version="10.0.0" />
    <PackageVersion Include="Scalar.AspNetCore" Version="2.0.0" />

    <!-- Observability -->
    <PackageVersion Include="Serilog.AspNetCore" Version="9.0.0" />
    <PackageVersion Include="OpenTelemetry.Extensions.Hosting" Version="1.10.0" />

    <!-- Testing — in-memory fakes + WebApplicationFactory, no Testcontainers -->
    <PackageVersion Include="xunit.v3" Version="1.0.0" />
    <PackageVersion Include="Microsoft.AspNetCore.Mvc.Testing" Version="10.0.0" />
  </ItemGroup>
</Project>
```

### Project File (.csproj) with Central Package Management

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <!-- API project: TargetFramework/LangVersion/AOT flags inherited from Directory.Build.props -->
  <PropertyGroup>
    <PublishAot>true</PublishAot>          <!-- API is the AOT-published composition root -->
  </PropertyGroup>

  <ItemGroup>
    <!-- No Version attribute — managed centrally -->
    <PackageReference Include="Mediator.Abstractions" />
    <PackageReference Include="Mediator.SourceGenerator" />   <!-- analyzer: API project ONLY -->
    <PackageReference Include="Microsoft.AspNetCore.OpenApi" />
    <PackageReference Include="Scalar.AspNetCore" />
    <PackageReference Include="Serilog.AspNetCore" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\MyApp.Application\MyApp.Application.csproj" />
    <ProjectReference Include="..\MyApp.Infrastructure\MyApp.Infrastructure.csproj" />
  </ItemGroup>
</Project>
```

### global.json (SDK Pinning)

```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature"
  }
}
```

### .slnx Solution Format

```xml
<Solution>
  <Folder Name="/src/">
    <Project Path="src/MyApp.Domain/MyApp.Domain.csproj" />
    <Project Path="src/MyApp.Application/MyApp.Application.csproj" />
    <Project Path="src/MyApp.Infrastructure/MyApp.Infrastructure.csproj" />
    <Project Path="src/MyApp.Api/MyApp.Api.csproj" />
  </Folder>
  <Folder Name="/tests/">
    <Project Path="tests/MyApp.Api.Tests/MyApp.Api.Tests.csproj" />
  </Folder>
</Solution>
```

### Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Solution | `CompanyName.AppName` or `AppName` | `MyApp.slnx` |
| Project | `AppName.Layer` | `MyApp.Api`, `MyApp.Domain` |
| Namespace | Matches folder path | `MyApp.Application.Orders.Commands` |
| Feature folder | PascalCase, plural, inside `.Application` | `Application/Orders/` |
| Test project | `ProjectName.Tests` | `MyApp.Api.Tests` |

## Anti-patterns

### Don't Scatter Package Versions

```xml
<!-- BAD — version in every .csproj, version drift -->
<PackageReference Include="Mediator.Abstractions" Version="2.0.0" />  <!-- in Project A -->
<PackageReference Include="Mediator.Abstractions" Version="3.0.0" />  <!-- in Project B -->

<!-- GOOD — central management, one version -->
<!-- Directory.Packages.props: <PackageVersion Include="Mediator.Abstractions" Version="3.0.0" /> -->
<!-- .csproj: <PackageReference Include="Mediator.Abstractions" /> -->
```

### Don't Repeat Build Properties

```xml
<!-- BAD — same properties in every .csproj -->
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
  <Nullable>enable</Nullable>
  <ImplicitUsings>enable</ImplicitUsings>
</PropertyGroup>

<!-- GOOD — once in Directory.Build.props, inherited everywhere -->
```

### Don't Mix Source and Test Projects

```
# BAD — tests mixed with source
src/
  MyApp.Api/
  MyApp.Api.Tests/    # test project in src/

# GOOD — clear separation
src/
  MyApp.Api/
tests/
  MyApp.Api.Tests/
```

## Decision Guide

| Scenario | Recommendation |
|----------|---------------|
| New solution | `.slnx` format |
| Package version management | `Directory.Packages.props` (central) |
| Shared build settings | `Directory.Build.props` |
| SDK version pinning | `global.json` |
| Common using directives | Global usings in `Directory.Build.props` |
| New long-lived service | Four projects (`.Domain`, `.Application`, `.Infrastructure`, `.Api`) — the reference default |
| Where feature folders go | Inside `.Application` (`Orders/Commands/`, `Orders/Queries/`), never under `.Api` |
| Large / modular app | Module-per-project group, each using the four-layer stack, with shared `Contracts` |
| Thin CRUD / short-lived MVP, no AOT need | Single-project Vertical Slice (`vertical-slice`) — deliberate fallback |
