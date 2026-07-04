---
name: ddd
description: >
  Domain-Driven Design tactical patterns for .NET applications. Covers aggregates,
  aggregate roots, value objects, domain events, domain services, strongly-typed IDs,
  and repository patterns for aggregate persistence.
  Load this skill when implementing DDD, working with aggregates, value objects,
  domain events, bounded contexts, or when the architecture-advisor recommends
  DDD + Clean Architecture. Pair with the clean-architecture skill.
---

# Domain-Driven Design (DDD)

## Core Principles

1. **Aggregates define consistency boundaries** — An aggregate is a cluster of entities and value objects treated as a single unit for data changes. All invariants within an aggregate are enforced in a single transaction. Cross-aggregate consistency is eventual.
2. **Value objects over primitives** — Replace primitive obsession with value objects. `Money`, `EmailAddress`, `OrderNumber` are not strings — they carry validation, equality, and behavior. Use C# records for immutable value objects.
3. **Domain events decouple side effects** — When something meaningful happens in the domain (OrderPlaced, PaymentReceived), raise a domain event. Side effects (send email, update read model, notify another aggregate) subscribe to these events. The aggregate stays focused on its own rules.
4. **Aggregate root is the sole entry point** — External code accesses an aggregate only through its root entity. Child entities are never loaded or modified independently. The root enforces all invariants for the entire aggregate.
5. **Repositories persist aggregates, not entities** — One repository per aggregate root, loading and saving the whole aggregate as a unit. No repository for child entities. The repository **interface lives in Domain**; the Infrastructure implementation uses ADO.NET + stored procedures (never EF Core — its AOT support is incomplete) and reconstructs aggregates via `Rehydrate()`.

## Patterns

### Aggregate Root

The aggregate root owns all access to its children and enforces invariants:

```csharp
// Domain/Orders/Order.cs
public sealed class Order : AggregateRoot
{
    private readonly List<OrderLine> _lines = [];

    private Order() { } // rehydration only

    public OrderNumber Number { get; private set; } = null!;
    public CustomerId CustomerId { get; private set; }
    public Money Total { get; private set; } = Money.Zero("USD");
    public OrderStatus Status { get; private set; }
    public DateTimeOffset PlacedAt { get; private set; }
    public IReadOnlyList<OrderLine> Lines => _lines.AsReadOnly();

    public static Order Place(CustomerId customerId, OrderNumber number, DateTimeOffset now)
    {
        var order = new Order
        {
            Id = Guid.CreateVersion7(),
            CustomerId = customerId,
            Number = number,
            Status = OrderStatus.Placed,
            PlacedAt = now
        };

        order.RaiseDomainEvent(new OrderPlaced(order.Id, customerId, now));
        return order;
    }

    public Result AddLine(ProductId productId, int quantity, Money unitPrice)
    {
        if (Status is not OrderStatus.Placed)
            return Result.Failure("Cannot modify a confirmed or cancelled order");

        if (quantity <= 0)
            return Result.Failure("Quantity must be positive");

        var existing = _lines.FirstOrDefault(l => l.ProductId == productId);
        if (existing is not null)
        {
            existing.IncreaseQuantity(quantity);
        }
        else
        {
            _lines.Add(new OrderLine(productId, quantity, unitPrice));
        }

        RecalculateTotal();
        return Result.Success();
    }

    public Result Confirm()
    {
        if (Status is not OrderStatus.Placed)
            return Result.Failure("Only placed orders can be confirmed");

        if (_lines.Count == 0)
            return Result.Failure("Cannot confirm an order with no lines");

        Status = OrderStatus.Confirmed;
        RaiseDomainEvent(new OrderConfirmed(Id));
        return Result.Success();
    }

    private void RecalculateTotal()
    {
        Total = _lines.Aggregate(Money.Zero(Total.Currency), (sum, line) => sum + line.Subtotal);
    }
}
```

### Value Objects as Records

Use C# records for immutable value objects with structural equality:

```csharp
// Domain/Common/Money.cs
public sealed record Money
{
    public decimal Amount { get; }
    public string Currency { get; }

    public Money(decimal amount, string currency)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(amount);
        ArgumentException.ThrowIfNullOrWhiteSpace(currency);

        Amount = amount;
        Currency = currency.ToUpperInvariant();
    }

    public static Money Zero(string currency) => new(0, currency);

    public static Money operator +(Money left, Money right)
    {
        if (left.Currency != right.Currency)
            throw new InvalidOperationException($"Cannot add {left.Currency} and {right.Currency}");
        return new Money(left.Amount + right.Amount, left.Currency);
    }
}

// Other value objects (EmailAddress, OrderNumber, etc.) follow the same pattern:
// sealed record, constructor validation, no public setters
```

### Strongly-Typed IDs

Prevent mixing up GUIDs from different entities. These are plain `readonly record struct`s — no framework attributes, so they stay AOT-clean and reference-free in Domain:

```csharp
// Domain/Common/StronglyTypedId.cs
public readonly record struct CustomerId(Guid Value)
{
    public static CustomerId New() => new(Guid.CreateVersion7());
    public override string ToString() => Value.ToString();
}

public readonly record struct ProductId(Guid Value)
{
    public static ProductId New() => new(Guid.CreateVersion7());
}

public readonly record struct OrderNumber(string Value)
{
    public override string ToString() => Value;
}
```

### Aggregate Materialization from ADO.NET

There is no EF Core value-converter or `IEntityTypeConfiguration` — the repository reads a stored-procedure result and calls a `static Rehydrate()` factory that maps columns **by index** and wraps primitives back into value objects and strongly-typed IDs. `Rehydrate()` reconstructs a row that was valid when it was stored, so it raises no events and runs no invariant checks (unlike `Place()`).

```csharp
// Domain/Orders/Order.cs — sits alongside the Place() factory
public static Order Rehydrate(
    OrderId id, CustomerId customerId, OrderNumber number,
    OrderStatus status, Money total, DateTimeOffset placedAt, IEnumerable<OrderLine> lines)
{
    var order = new Order { Id = id, CustomerId = customerId, Number = number, Status = status, PlacedAt = placedAt };
    order._lines.AddRange(lines);
    order.Total = total;
    return order;   // no RaiseDomainEvent — already-persisted state
}

// Infrastructure/Persistence/OrderRepository.cs — map by column index
await using var reader = await cmd.ExecuteReaderAsync(ct);
if (!await reader.ReadAsync(ct)) return null;

return Order.Rehydrate(
    new OrderId(reader.GetGuid(0)),
    new CustomerId(reader.GetGuid(1)),
    new OrderNumber(reader.GetString(2)),
    (OrderStatus)reader.GetInt32(3),
    new Money(reader.GetDecimal(4), reader.GetString(5)),
    reader.GetDateTimeOffset(6),
    lines);
```

Why column-index mapping: it is reflection-free (Dapper's name-based mapping is not AOT-safe) and the fastest path from a data reader to an object. The stored proc owns the column order — the DBA contract and the `Rehydrate()` signature move together.

### Domain Events and the Transactional Outbox

Aggregates raise domain events; the command handler drains them and writes each as a row to the outbox table **in the same SQL transaction** as the aggregate change. A separate `BackgroundService` (SQL Server CDC, checkpointed by LSN) publishes them to the broker later. Never publish to the broker in the handler — that is a dual-write and loses events on partial failure.

```csharp
// Domain/Common/AggregateRoot.cs
public abstract class AggregateRoot : Entity
{
    private readonly List<IDomainEvent> _domainEvents = [];
    public IReadOnlyList<IDomainEvent> DomainEvents => _domainEvents.AsReadOnly();
    protected void RaiseDomainEvent(IDomainEvent domainEvent) => _domainEvents.Add(domainEvent);
    public void ClearDomainEvents() => _domainEvents.Clear();
}

// A plain marker interface — no INotification/mediator coupling on the AOT stack.
// A non-positional DomainEvent base stamps EventId/OccurredAt in its constructor.
public interface IDomainEvent { Guid EventId { get; } DateTimeOffset OccurredAt { get; } }

// Domain/Orders/Events/OrderPlaced.cs — simple positional record
public sealed record OrderPlaced(OrderId OrderId, CustomerId CustomerId, DateTimeOffset PlacedAt) : DomainEvent;

// Application/Orders/Commands/CreateOrder/CreateOrderHandler.cs — write events to the outbox, then commit
await orders.AddAsync(order, ct);
foreach (var evt in order.DomainEvents)
    await outbox.AddAsync(evt, ct);              // same connection + transaction as the aggregate write
order.ClearDomainEvents();
await uow.SaveChangesAsync(ct);                  // one atomic commit — aggregate + outbox rows
```

The CDC relay and its resilience pipeline live in the **messaging** skill. Domain events stay in-process, same transaction; integration events cross services via the outbox.

### Domain Services

For logic that does not belong to a single aggregate:

```csharp
// Domain/Orders/Services/PricingService.cs
// Coordinates logic across aggregates — takes domain interfaces, returns value objects
public sealed class PricingService(IDiscountPolicy discountPolicy)
{
    public Money CalculatePrice(ProductId productId, int quantity, Money unitPrice, CustomerId customerId)
    {
        var subtotal = new Money(unitPrice.Amount * quantity, unitPrice.Currency);
        var discount = discountPolicy.GetDiscount(customerId, productId, quantity);
        return new Money(subtotal.Amount * (1 - discount), subtotal.Currency);
    }
}
```

## Anti-patterns

### Oversized Aggregates

```csharp
// BAD — Customer aggregate owns everything the customer touches
public class Customer : AggregateRoot
{
    public List<Order> Orders { get; } = [];        // should be separate aggregate
    public List<Payment> Payments { get; } = [];     // should be separate aggregate
    public List<Address> Addresses { get; } = [];    // might be OK as child
    public ShoppingCart Cart { get; set; }            // should be separate aggregate
}

// GOOD — small, focused aggregates linked by ID
public class Customer : AggregateRoot
{
    public CustomerName Name { get; private set; }
    public EmailAddress Email { get; private set; }
    // Orders, Payments, Cart are separate aggregates referencing CustomerId
}
```

### Domain Events for Intra-Aggregate Logic

```csharp
// BAD — using events for logic within the same aggregate
order.RaiseDomainEvent(new OrderLineAdded(line));
// Then a handler recalculates the total... but you're in the same aggregate!

// GOOD — just call the method directly within the aggregate
_lines.Add(line);
RecalculateTotal();  // private method, no event needed
```

### Value Objects with Identity

```csharp
// BAD — value object with an Id (it's an entity then!)
public record Address
{
    public Guid Id { get; init; }  // value objects don't have identity
    public string Street { get; init; }
}

// GOOD — value objects are defined by their attributes, not an Id
public record Address(string Street, string City, string PostalCode, string Country);
```

### Anemic Aggregates

```csharp
// BAD — aggregate is just a data bag, service does all the work
public class Order : AggregateRoot
{
    public OrderStatus Status { get; set; }  // public setter!
    public List<OrderLine> Lines { get; set; } = [];
}

// Service directly manipulates order state
order.Status = OrderStatus.Confirmed;  // no invariant check!
order.Lines.Add(newLine);              // no validation!

// GOOD — aggregate encapsulates rules (see Aggregate Root pattern above)
order.Confirm();  // validates status, raises event
order.AddLine(productId, quantity, unitPrice);  // validates, recalculates
```

## Decision Guide

| Scenario | Recommendation |
|----------|---------------|
| When to use DDD | Complex domain with business rules that go beyond CRUD |
| When to use value objects | Any concept with validation rules or equality based on attributes, not identity |
| Aggregate size | Keep small — typically 1 root entity + 0-3 child entities. Load the whole aggregate every time |
| Domain events vs integration events | Domain events: within bounded context, same transaction. Integration events: cross-context, via message bus |
| Strongly-typed IDs | Always for aggregate root IDs that cross boundaries. Optional for child entity IDs |
| When NOT to use DDD | Simple CRUD, settings, audit logs, read models — use plain entities |
| Persisting an aggregate | One repository per aggregate root (interface in Domain, ADO.NET impl in Infrastructure); read queries bypass it |
| Domain services | Only when logic requires multiple aggregates or external data the aggregate should not know about |
