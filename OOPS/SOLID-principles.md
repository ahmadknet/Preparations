# SOLID Principles (with Diagrams)

SOLID is a set of five object-oriented design principles that make code easier to maintain, extend, and test. Examples are in C#.

![SOLID at a glance](images/0-overview.svg)

---

## S - Single Responsibility Principle (SRP)

> A class should have one, and only one, reason to change.

![SRP](/images/1-srp.svg)

```csharp
// Violates SRP: business logic, persistence and notification in one class
public class InvoiceService
{
    public void Calculate(Invoice i) { /* ... */ }
    public void SaveToDb(Invoice i) { /* ... */ }
    public void SendEmail(Invoice i) { /* ... */ }
}

// Better: one responsibility each
public class InvoiceCalculator { /* ... */ }
public class InvoiceRepository { /* ... */ }
public class InvoiceNotifier   { /* ... */ }
```

**Smell:** a class whose name ends in "Manager" or "Service" and keeps growing; changes for unrelated reasons touch the same file.

---

## O - Open/Closed Principle (OCP)

> Software entities should be open for extension but closed for modification.

![OCP](images/2-ocp.svg)

```csharp
public interface IDiscount { decimal Apply(decimal amount); }

public class SeasonalDiscount : IDiscount
{
    public decimal Apply(decimal amount) => amount * 0.9m;
}

public class PriceCalculator
{
    public decimal Total(decimal amount, IDiscount discount) => discount.Apply(amount);
}
```

A new discount means a new class. `PriceCalculator` and its tests stay untouched.

**Smell:** long `if/else` or `switch` chains on a type that grow with every new feature.

---

## L - Liskov Substitution Principle (LSP)

> Subtypes must be substitutable for their base types without breaking correctness.

![LSP](images/3-lsp.svg)

```csharp
// Violation: Square changes the behaviour callers expect from Rectangle
public class Rectangle
{
    public virtual int Width  { get; set; }
    public virtual int Height { get; set; }
}
public class Square : Rectangle
{
    public override int Width  { set { base.Width = base.Height = value; } }
    public override int Height { set { base.Width = base.Height = value; } }
}

// Better: model the shared contract instead
public interface IShape { int Area(); }
public class Rectangle : IShape { /* ... */ }
public class Square    : IShape { /* ... */ }
```

**Smell:** overrides that throw `NotImplementedException`, strengthen preconditions, or need `is`/`as` type checks in callers.

---

## I - Interface Segregation Principle (ISP)

> Clients should not be forced to depend on methods they do not use.

![ISP](images/4-isp.svg)

```csharp
// Too fat
public interface IWorker { void Work(); void Eat(); }

// Better
public interface IWorkable { void Work(); }
public interface IFeedable { void Eat(); }

public class Robot : IWorkable { public void Work() { } }
public class Human : IWorkable, IFeedable
{
    public void Work() { }
    public void Eat()  { }
}
```

**Smell:** empty or throwing method implementations just to satisfy an interface.

---

## D - Dependency Inversion Principle (DIP)

> High-level modules should depend on abstractions, not on concrete implementations.

![DIP](images/5-dip.svg)

```csharp
public class OrderService
{
    private readonly IOrderRepository _repo;
    public OrderService(IOrderRepository repo) => _repo = repo;
}

// Program.cs
services.AddScoped<IOrderRepository, SqlOrderRepository>();
```

In unit tests, inject a `FakeOrderRepository` and no database is needed.

> Note: DIP (the principle) is not the same as DI (dependency injection, the technique) or an IoC container (the tooling). DI and containers are ways to apply DIP.

**Smell:** `new SqlOrderRepository()` inside business classes.

---

## How They Fit Together

| Principle | Keeps your code... | Works well with |
|-----------|--------------------|-----------------|
| SRP | focused and small | ISP |
| OCP | extensible without edits | DIP, LSP |
| LSP | honest about contracts | OCP |
| ISP | lean at the boundaries | SRP |
| DIP | decoupled and testable | OCP |

## Interview Tips

1. **Lead with an example you have actually applied**, such as using DIP and DI in ASP.NET Core to make a service unit-testable.
2. **Show the trade-off.** Over-applying SOLID creates needless interfaces and indirection. Abstract when you have a real second implementation or a real testing need, not "just in case".
3. **Common questions**
   - How does OCP relate to the Strategy pattern?
   - Why does `Square : Rectangle` violate LSP?
   - What is the difference between DIP, DI, and IoC?
   - How would you refactor a 2,000-line service class?
