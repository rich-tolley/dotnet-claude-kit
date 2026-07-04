---
name: testing
description: >
  Testing strategy for .NET 10 applications. Covers xUnit v3, WebApplicationFactory
  over handwritten in-memory fakes (the default), testing BackgroundService /
  IHealthCheck / the DI graph directly, Verify snapshot testing, and the AAA pattern.
  Load this skill when writing tests, setting up test infrastructure, reviewing
  test coverage, or when the user mentions "test", "xUnit", "WebApplicationFactory",
  "integration test", "unit test", "in-memory fake", "fake repository", "bUnit",
  "snapshot test", "Verify", "test coverage", "AAA pattern", "WireMock", or
  "FakeTimeProvider".
---

# Testing (.NET 10)

## Core Principles

1. **Integration tests over handwritten fakes are the highest-value tests** — A single `WebApplicationFactory` test drives the real HTTP pipeline (routing, binding, validation, endpoints, handlers, DI) against handwritten in-memory fakes. This is the reference-stack default: AOT-published services use ADO.NET/stored procedures, so there is no EF provider to swap and no real DB is spun up per test.
2. **Fakes must enforce real behavior** — An `InMemoryProductRepository` enforces the same invariants as production (SKU uniqueness, not-found semantics). A `FakeUnitOfWork` exposes `SaveCallCount`. A fake that always succeeds hides bugs; a fake that mirrors the contract catches them.
3. **A fake-swapping factory does not test the real DI graph** — Removing `IHostedService`/`IHealthCheck` and injecting fakes means the real `BackgroundService`, health checks, and DI wiring are never exercised. Test those **directly** (see the DI-graph section). This is the lesson most test suites miss.
4. **AAA pattern is mandatory** — Every test has three clearly separated sections: Arrange, Act, Assert. No mixing.
5. **Test behavior, not implementation** — Assert on observable outcomes (HTTP status, fake state, published events), not on which internal methods were called. Tests should survive refactoring.

## Patterns

### xUnit v3 Basics

```csharp
public class CreateProductHandlerTests
{
    [Fact]
    public async Task Handle_WithValidCommand_ReturnsProductId()
    {
        // Arrange
        var repo = new InMemoryProductRepository();
        var uow = new FakeUnitOfWork();
        var clock = new FakeTimeProvider(new DateTimeOffset(2025, 1, 15, 0, 0, 0, TimeSpan.Zero));
        var handler = new CreateProductCommandHandler(repo, uow, clock);
        var command = new CreateProductCommand("Widget", "SKU-1", 9.99m);

        // Act
        var result = await handler.Handle(command, CancellationToken.None);

        // Assert
        Assert.True(result.IsSuccess);
        Assert.NotEqual(Guid.Empty, result.Value);
        Assert.Equal(1, uow.SaveCallCount);
    }

    [Theory]
    [InlineData("")]
    [InlineData(null)]
    public async Task Handle_WithInvalidSku_ReturnsValidationError(string? sku)
    {
        // Arrange
        var handler = new CreateProductCommandHandler(new InMemoryProductRepository(), new FakeUnitOfWork(), TimeProvider.System);

        // Act
        var result = await handler.Handle(new CreateProductCommand("Widget", sku!, 9.99m), CancellationToken.None);

        // Assert
        Assert.False(result.IsSuccess);
        Assert.StartsWith("Validation.", result.Error.Code);
    }
}
```

### Integration Tests with WebApplicationFactory + In-Memory Fakes

The highest-value pattern. Drive the full HTTP pipeline, swapping only the data-access boundary (repository interfaces + `IUnitOfWork`) for fakes. Everything else — endpoints, Mediator dispatch, JSON, validation — is the real production wiring.

```csharp
// Fixtures/ApiFactory.cs
public sealed class ApiFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureServices(services =>
        {
            // Swap the data-access boundary for fakes that enforce real behavior.
            services.RemoveAll<IProductRepository>();
            services.RemoveAll<IUnitOfWork>();
            services.AddSingleton<InMemoryProductRepository>();
            services.AddSingleton<IProductRepository>(sp => sp.GetRequiredService<InMemoryProductRepository>());
            services.AddSingleton<IUnitOfWork, FakeUnitOfWork>();
        });
    }
}
```

```csharp
// Fakes/InMemoryProductRepository.cs — enforces the real contract, not a rubber stamp
public sealed class InMemoryProductRepository : IProductRepository
{
    private readonly Dictionary<Guid, Product> _byId = [];
    private readonly HashSet<string> _skus = [];

    public ValueTask<bool> SkuExistsAsync(string sku, CancellationToken ct) =>
        ValueTask.FromResult(_skus.Contains(sku));

    public ValueTask AddAsync(Product product, CancellationToken ct)
    {
        if (!_skus.Add(product.Sku.Value))          // real uniqueness invariant
            throw new InvalidOperationException("Duplicate SKU inserted — repository contract violated.");
        _byId[product.Id.Value] = product;
        return ValueTask.CompletedTask;
    }

    public ValueTask<Product?> GetByIdAsync(ProductId id, CancellationToken ct) =>
        ValueTask.FromResult(_byId.GetValueOrDefault(id.Value));
}

// Fakes/FakeUnitOfWork.cs — observable state instead of a mock verification
public sealed class FakeUnitOfWork : IUnitOfWork
{
    public int SaveCallCount { get; private set; }
    public ValueTask<int> SaveChangesAsync(CancellationToken ct)
    {
        SaveCallCount++;
        return ValueTask.FromResult(1);
    }
}
```

```csharp
// Tests/Products/CreateProductTests.cs
public sealed class CreateProductTests(ApiFactory factory) : IClassFixture<ApiFactory>
{
    private readonly HttpClient _client = factory.CreateClient();

    [Fact]
    public async Task CreateProduct_ReturnsCreated_WithValidRequest()
    {
        // Arrange
        var request = new CreateProductRequest("Widget", "SKU-1", 9.99m);

        // Act
        var response = await _client.PostAsJsonAsync("/api/products", request);

        // Assert
        Assert.Equal(HttpStatusCode.Created, response.StatusCode);
        var product = await response.Content.ReadFromJsonAsync<ProductResponse>();
        Assert.NotNull(product);
        Assert.NotEqual(Guid.Empty, product.Id);
    }

    [Fact]
    public async Task CreateProduct_ReturnsConflict_WithDuplicateSku()
    {
        // Arrange
        var request = new CreateProductRequest("Widget", "SKU-1", 9.99m);
        await _client.PostAsJsonAsync("/api/products", request);

        // Act
        var response = await _client.PostAsJsonAsync("/api/products", request);

        // Assert
        Assert.Equal(HttpStatusCode.Conflict, response.StatusCode);
    }
}
```

### Testing the BackgroundService, Health Checks, and DI Graph Directly

The factory above deliberately swaps fakes — so it never runs the real `OutboxProcessor` (`BackgroundService`), the real `IHealthCheck`, or proves the production DI graph resolves. Those need direct tests. Missing this is the single biggest gap in fake-based suites.

```csharp
// Prove the real Infrastructure DI graph resolves — catches Singleton-consuming-Scoped
// (host throws), missing registrations, and captive dependencies.
[Fact]
public void AddInfrastructure_BuildsValidScopedGraph()
{
    // Arrange
    var services = new ServiceCollection();
    services.AddSingleton(TimeProvider.System);
    services.AddInfrastructure(BuildConfiguration());   // the REAL registration, no fakes

    // Act — validateScopes:true throws if a Singleton captures a Scoped service
    using var provider = services.BuildServiceProvider(validateScopes: true);
    var hosted = provider.GetServices<IHostedService>();

    // Assert
    Assert.Contains(hosted, h => h is OutboxProcessor);
}

// Construct a health check in isolation and assert its verdict.
[Fact]
public async Task OutboxHealthCheck_WhenBacklogExceedsThreshold_ReportsUnhealthy()
{
    // Arrange
    var repo = new InMemoryOutboxRepository();
    repo.SeedUnprocessed(count: 5_000);
    var check = new OutboxBacklogHealthCheck(repo, threshold: 1_000);

    // Act
    var result = await check.CheckHealthAsync(new HealthCheckContext(), CancellationToken.None);

    // Assert
    Assert.Equal(HealthStatus.Unhealthy, result.Status);
}

// Drive the BackgroundService loop directly with a real scope factory + fakes behind it.
[Fact]
public async Task OutboxProcessor_PublishesUnprocessedMessages()
{
    // Arrange
    var outbox = new InMemoryOutboxRepository();
    outbox.SeedUnprocessed(count: 3);
    var publisher = new RecordingEventPublisher();
    var processor = new OutboxProcessor(BuildScopeFactory(outbox, publisher), TimeProvider.System);

    // Act
    await processor.ProcessBatchAsync(CancellationToken.None);   // exposed for testability

    // Assert
    Assert.Equal(3, publisher.PublishedCount);
    Assert.Equal(0, outbox.UnprocessedCount);
}
```

### Testcontainers — Fallback Only (EF Fallback Path)

Only when a project takes the deliberate EF Core / `DbContext`-direct fallback (see `vertical-slice`) do you need a real database in tests. Then use Testcontainers with the real provider — never the EF in-memory provider, which has different behavior (no constraints, no transactions, no SQL translation). This is not the reference-stack default.

```csharp
// FALLBACK ONLY — real database for the EF-based VSA fallback stack
private readonly PostgreSqlContainer _postgres = new PostgreSqlBuilder().WithImage("postgres:17").Build();
// ... services.RemoveAll<DbContextOptions<AppDbContext>>(); services.AddDbContext(o => o.UseNpgsql(...));
```

### Verify Snapshot Testing

Use Verify for complex response objects where manual assertions would be fragile.

```csharp
[Fact]
public async Task GetProduct_MatchesSnapshot()
{
    // Arrange
    var factory = new ApiFactory();
    var client = factory.CreateClient();

    // Act
    var response = await client.GetAsync("/api/products/known-id");
    var content = await response.Content.ReadAsStringAsync();

    // Assert — compares against a stored .verified.txt file
    await Verify(content);
}
```

On first run, Verify creates a `.verified.txt` file. On subsequent runs, it compares output and fails with a diff if it changes.

### Test Data Builders

```csharp
public sealed class ProductBuilder
{
    private string _name = "default-widget";
    private string _sku = "SKU-DEFAULT";
    private decimal _price = 9.99m;

    public ProductBuilder WithSku(string sku) { _sku = sku; return this; }
    public ProductBuilder WithPrice(decimal price) { _price = price; return this; }

    public Product Build() => Product.Create(_name, _sku, _price).Value;
}

// Usage
var product = new ProductBuilder().WithSku("SKU-VIP").WithPrice(49.99m).Build();
```

### Testing Time-Dependent Code

Use `TimeProvider` and `FakeTimeProvider` from `Microsoft.Extensions.TimeProvider.Testing`.

```csharp
[Fact]
public async Task ExpireProducts_MarksStalePendingAsExpired()
{
    // Arrange
    var clock = new FakeTimeProvider(new DateTimeOffset(2025, 6, 1, 0, 0, 0, TimeSpan.Zero));
    var repo = new InMemoryProductRepository();
    var product = Product.Create("Widget", "SKU-1", 9.99m).Value;
    await repo.AddAsync(product, CancellationToken.None);
    clock.Advance(TimeSpan.FromDays(31));
    var handler = new ExpireProductsCommandHandler(repo, new FakeUnitOfWork(), clock);

    // Act
    await handler.Handle(new ExpireProductsCommand(), CancellationToken.None);

    // Assert
    var updated = await repo.GetByIdAsync(product.Id, CancellationToken.None);
    Assert.Equal(ProductStatus.Expired, updated!.Status);
}
```

### Test Naming Convention

Use the pattern: `MethodName_StateUnderTest_ExpectedBehavior`

```csharp
[Fact] public async Task Handle_WithValidCommand_ReturnsProductId() { }
[Fact] public async Task Handle_WithDuplicateSku_ReturnsConflict() { }
[Fact] public async Task GetProduct_WithNonExistentId_ReturnsNotFound() { }
```

## Anti-patterns

### Don't Use a Rubber-Stamp Fake or the EF In-Memory Provider

```csharp
// BAD — the EF in-memory provider hides real SQL behavior, transactions, constraints;
// on the reference stack there is no EF provider to swap in the first place.
services.AddDbContext<AppDbContext>(o => o.UseInMemoryDatabase("TestDb"));

// GOOD — a handwritten fake that enforces the real contract (SKU uniqueness here)
public sealed class InMemoryProductRepository : IProductRepository
{
    private readonly HashSet<string> _skus = [];
    public ValueTask AddAsync(Product p, CancellationToken ct)
    {
        if (!_skus.Add(p.Sku.Value))
            throw new InvalidOperationException("Duplicate SKU — contract violated.");
        return ValueTask.CompletedTask;
    }
}
```

### Don't Assume a Fake-Swapping Factory Tested the Real Wiring

```csharp
// BAD — factory removed the hosted service and health checks, so the OutboxProcessor
// and DI graph are never exercised; a broken registration ships green.
builder.ConfigureServices(s => { s.RemoveAll<IHostedService>(); s.RemoveAll<IHealthCheck>(); });
// ...and no other test ever touches them.

// GOOD — test them directly, against the REAL registration
services.AddInfrastructure(config);
using var provider = services.BuildServiceProvider(validateScopes: true);
Assert.Contains(provider.GetServices<IHostedService>(), h => h is OutboxProcessor);
```

### Don't Test Implementation Details

```csharp
// BAD — verifying a specific method was called on a mock
mock.Verify(x => x.AddAsync(It.IsAny<Product>()), Times.Once);

// GOOD — assert the observable outcome via the fake's state
Assert.NotNull(await repo.GetByIdAsync(id, ct));
Assert.Equal(1, uow.SaveCallCount);
```

### Don't Share Mutable State Between Tests

```csharp
// BAD — static shared fake accumulates state across tests
private static readonly InMemoryProductRepository Shared = new();

// GOOD — fresh fake per test, or a fresh factory per class fixture
private readonly InMemoryProductRepository _repo = new();
```

### Don't Write Assertion-Free Tests

```csharp
// BAD — no assertion, only checks it doesn't throw
[Fact]
public async Task CreateProduct_Works() => await handler.Handle(command, default);

// GOOD — assert the expected outcome
[Fact]
public async Task CreateProduct_PersistsToRepository()
{
    var result = await handler.Handle(command, default);
    Assert.NotNull(await repo.GetByIdAsync(new ProductId(result.Value), default));
}
```

## Decision Guide

| Scenario | Recommendation |
|----------|---------------|
| Testing an API endpoint | `WebApplicationFactory` over in-memory fakes |
| Testing a command/query handler | Direct unit test with `InMemoryProductRepository` + `FakeUnitOfWork` |
| Verifying the DI graph resolves | Build the real `AddInfrastructure()` graph with `validateScopes: true` |
| Testing a `BackgroundService` (outbox) | Construct it directly with a scope factory over fakes |
| Testing an `IHealthCheck` | Construct the check in isolation, assert `HealthStatus` |
| EF Core fallback stack needs a DB | Testcontainers (real provider) — fallback only, never in-memory provider |
| Complex response validation | Verify snapshot testing |
| Time-dependent logic | `FakeTimeProvider` |
| External API dependency | `WireMock.Net` or `HttpMessageHandler` stub |
| Third-party boundary you don't own | Mock it (NSubstitute); never mock code you own |
| Parameterized test cases | `[Theory]` with `[InlineData]` or `[MemberData]` |
| Shared expensive fixture | `IClassFixture<T>` |
