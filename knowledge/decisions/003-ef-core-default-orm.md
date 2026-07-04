# ADR-003: EF Core as the Default ORM

## Status

Superseded by [ADR-005: Single Reference Architecture (AOT Clean + DDD + CQRS)](005-multi-architecture.md)

> **Note:** This ADR originally made EF Core (used via `DbContext` directly, with no repository abstraction) the default data-access strategy. The kit's reference stack now targets **Native AOT**, and EF Core's AOT support is incomplete. The default data-access strategy is now **ADO.NET + stored procedures via `Microsoft.Data.SqlClient`, with repository *interfaces* in the Domain and a scoped `UnitOfWork`**. EF Core (and Dapper) are retained only as the **non-AOT fallback path**. This ADR is kept as a historical record.

## Context

Every data-driven .NET application needs a data-access strategy. The .NET ecosystem offers several approaches:

- **ADO.NET (`Microsoft.Data.SqlClient`):** Direct `SqlCommand`/`SqlDataReader`. Zero reflection, fully Native-AOT-compatible, maximum control. More boilerplate, mapped by hand.
- **Entity Framework Core:** Microsoft's first-party ORM. LINQ-to-SQL translation, change tracking, migrations. Rich, productive — but relies on runtime model building and query translation that are not yet fully AOT-safe.
- **Dapper:** Micro-ORM that maps raw SQL results to objects **by reflection** — incompatible with trimming/AOT guarantees.
- **Marten / RepoDB:** Document and hybrid ORMs; same reflection concerns under AOT.

### Evaluation Criteria (revised for the AOT reference stack)

1. **Native-AOT compatibility.** Does the approach work with `PublishAot=true` and zero runtime reflection?
2. **Performance and cold start.** Startup cost and per-query overhead under scale-to-zero hosting.
3. **Control over SQL.** Predictable, reviewable database access.
4. **Testability.** Can data access be faked in-process without a real database?
5. **Productivity.** Cost of adding CRUD and queries.

### Observations

- **ADO.NET + stored procedures** is the only approach on this list that is fully AOT-safe today. Every query and command calls a stored procedure named `{Entity}_{Verb}` with `CommandType.StoredProcedure`; rows map by column index in an aggregate's `Rehydrate(...)`. It costs more boilerplate but removes all reflection and keeps SQL out of C#.
- **EF Core** remains the most productive option for non-AOT applications, but its AOT support is incomplete (model building, query pipeline, and migrations lean on reflection and IL that the trimmer cannot fully preserve).
- **Dapper** maps by reflection and so cannot be part of the AOT reference stack.

## Decision

**The default data-access strategy is ADO.NET + stored procedures via `Microsoft.Data.SqlClient`.**

- Repository **interfaces live in the Domain** (`IProductRepository`); implementations live in Infrastructure. This is a required part of the reference stack, not an anti-pattern — it keeps the Domain package-free and lets the AOT-published API depend only on abstractions.
- A **scoped `UnitOfWork`** owns the `SqlConnection`/`SqlTransaction`. Command repositories share it so the aggregate write and the outbox row commit atomically.
- **Query handlers** open a read-only connection via a `ConnectionFactory` and return DTOs — they never load aggregates.

### Default usage pattern

```csharp
// Infrastructure — stored procedure call, column-index mapping
public sealed class ProductRepository(IUnitOfWork uow) : IProductRepository
{
    public async Task<Product?> GetByIdAsync(ProductId id, CancellationToken ct)
    {
        await using var cmd = uow.CreateCommand("dbo.Product_GetById");
        cmd.CommandType = CommandType.StoredProcedure;
        cmd.Parameters.AddWithValue("@Id", id.Value);

        await using var reader = await cmd.ExecuteReaderAsync(ct);
        return await reader.ReadAsync(ct)
            ? Product.Rehydrate(
                new ProductId(reader.GetGuid(0)),
                reader.GetString(1),
                reader.GetString(2))
            : null;
    }
}
```

### Fallback: EF Core / Dapper (non-AOT only)

When the service does **not** require Native AOT and the domain is thin (short-lived MVP, CRUD-only), EF Core used via `DbContext` directly is a legitimate fallback — see the `ef-core` skill and ADR-005. Dapper is acceptable there for read-heavy reporting queries. Neither is part of the AOT reference stack.

## Consequences

### Positive

- Fully Native-AOT-compatible: no runtime reflection in the data layer.
- Predictable, reviewable SQL held in stored procedures; sub-millisecond query overhead and fast cold start.
- Domain-owned repository interfaces make command/query handlers trivial to fake in-process (see the testing rules).

### Negative

- More boilerplate than an ORM: hand-written mapping and stored procedures per operation.
- Schema evolution is managed via SQL scripts rather than ORM migrations.
- Teams accustomed to LINQ face a learning curve.

### Mitigations

- The reference-stack skills (`architecture-advisor`, `clean-architecture`, `ddd`) show the repository/`UnitOfWork`/`Rehydrate` patterns end-to-end.
- `common-antipatterns.md` documents the reflection traps that rule EF Core/Dapper out of the AOT path, and the correct ADO.NET/stored-proc guidance.
- The `ef-core` skill remains available for the non-AOT fallback path.
