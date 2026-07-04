---
alwaysApply: true
description: >
  Enforces testing strategy, patterns, and naming conventions for .NET
  projects using xUnit, WebApplicationFactory, and in-memory fakes.
---

# Testing Rules

## Strategy

- **Integration tests first, in-process.** Use `WebApplicationFactory<Program>` to run the real HTTP pipeline (routing, middleware, serialization, DI wiring) against handwritten in-memory fakes. This runs in milliseconds — no database, no network — and catches the wiring bugs unit tests miss.
- **Handwritten fakes, not an in-memory database.** The reference stack uses ADO.NET + stored procedures, so there is no ORM in-memory provider to lean on. Write real fakes for infrastructure interfaces (`InMemoryProductRepository` enforcing SKU uniqueness, `FakeUnitOfWork` exposing `SaveCallCount`, `FakeOutboxRepository` exposing published messages). Fakes test real behaviour; the compiler keeps them in sync with the interfaces.

```csharp
// DO — real HTTP pipeline over in-memory fakes
public sealed class TestWebAppFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder) =>
        builder.UseEnvironment("Testing").ConfigureServices(s =>
        {
            s.RemoveAll<IProductRepository>();
            s.AddSingleton<IProductRepository, InMemoryProductRepository>();
        });
}

// DON'T — EF in-memory provider (different behaviour) or mocking a repo you own
options.UseInMemoryDatabase("TestDb");
```

## Swapped Fakes Hide Whole Classes of Bug

- **The factory that swaps fakes never exercises the real hosted services, health checks, or DI graph — test those directly.** `TestWebAppFactory` typically `RemoveAll<IHostedService>()` / `RemoveAll<IHealthCheck>()` before the host builds, so a `BackgroundService` that illegally consumes a scoped service, or a health check pointing at the wrong resource, passes every HTTP test. Add a test that builds `AddInfrastructure()` with `validateScopes: true` and resolves `IHostedService`, and a test that constructs each health-check class in isolation.

## Test Structure

- **AAA with blank-line separation.** Arrange, Act, Assert — each section immediately identifiable.

```csharp
[Fact]
public async Task CreateOrder_ValidRequest_ReturnsCreated()
{
    // Arrange
    var client = _factory.CreateClient();
    var request = new CreateOrderRequest("SKU-1", Quantity: 2);

    // Act
    var response = await client.PostAsJsonAsync("/api/v1/orders", request);

    // Assert
    response.StatusCode.Should().Be(HttpStatusCode.Created);
}
```

- **One behaviour per test.** Assert multiple properties of the same result, but never two separate behaviours in one test — separate behaviours need separate tests so failures are specific.

## Naming

- **`MethodName_Scenario_ExpectedResult`.** The test name is the specification — clear and searchable.

```
GetProductAsync_ProductDoesNotExist_ReturnsNotFound
CreateProduct_DuplicateSku_ReturnsConflict
```

## Fixtures and Mocking

- **Shared fixtures for expensive setup; reset fakes between tests.** Share the `WebApplicationFactory` via `IClassFixture<T>`; clear fake state in `DisposeAsync` so tests stay independent.
- **No mocking frameworks for things you own — write fakes.** Mocking your own interfaces couples tests to implementation details and breaks on refactor. Reserve mocks (NSubstitute is fine) for third-party boundaries you cannot control — e.g. an Azure SDK client injected into a health check.

## Behavior Over Implementation

- **Test observable outcomes, not internals.** Assert on the HTTP response, the fake's recorded state, or the published event — never on which internal methods were called. Tests coupled to internals break on every refactor.
