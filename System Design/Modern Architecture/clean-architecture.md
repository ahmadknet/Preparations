# Clean Architecture in C# and .NET Core

**Clean Architecture** organizes an application into concentric layers where all source code dependencies point inward toward the core business logic. This design decouples domain rules from frameworks, databases, and UI concerns, making the system easier to test, maintain, and evolve.

---

## 1. The Core Rule: Dependency Inversion

The defining constraint of Clean Architecture is **The Dependency Rule**:
- Inner layers define **interfaces (abstractions)**.
- Outer layers **implement** them.
- Inner layers **never** reference outer projects or external infrastructure frameworks (like Entity Framework Core or ASP.NET Core).

```text
+-------------------------------------------------------------------+
| Presentation (*.API / *.Web)                                      |
|   +-----------------------------------------------------------+   |
|   | Infrastructure (*.Infrastructure)                         |   |
|   |   +---------------------------------------------------+   |   |
|   |   | Application (*.Application)                       |   |   |
|   |   |   +-------------------------------------------+   |   |   |
|   |   |   | Domain (*.Domain)                         |   |   |   |
|   |   |   | Entities, Value Objects, Domain Events    |   |   |   |
|   |   |   +-------------------------------------------+   |   |   |
|   |   | Use Cases, CQRS, DTOs, Interfaces                 |   |   |
|   |   +---------------------------------------------------+   |   |
|   | EF Core DbContext, Repositories, External Services        |   |
|   +-----------------------------------------------------------+   |
| Controllers / Minimal APIs, Middleware, Composition Root          |
+-------------------------------------------------------------------+
                  Dependencies point strictly INWARD --->
```

---

## 2. The Four Standard .NET Solution Layers

In a typical ASP.NET Core solution, these concentric circles map to four separate projects:

| Layer (Project) | Role & Contents | Project References |
| :--- | :--- | :--- |
| **1. Domain** (`*.Domain`) | Enterprise-wide business rules, entities, value objects, domain events, enums, and domain exceptions. | **None** (Pure C#) |
| **2. Application** (`*.Application`) | Application-specific use cases, CQRS commands/queries, DTOs, validation rules, and interfaces (`IRepository`, `IEmailService`). | `Domain` only |
| **3. Infrastructure** (`*.Infrastructure`) | Implements interfaces defined in Application using EF Core (`DbContext`), repositories, external APIs, file systems, and email/SMS clients. | `Application` (and transitively `Domain`) |
| **4. Presentation** (`*.API` or `*.Web`) | Entry point handling HTTP requests, Minimal APIs or Controllers, middleware, and the Composition Root (`Program.cs`) for Dependency Injection. | `Application` and `Infrastructure` (strictly for DI registration) |

---

## 3. Solution Scaffolding & Folder Structure

### Quick CLI Setup
```bash
dotnet new sln -n MyApp
dotnet new classlib -n MyApp.Domain
dotnet new classlib -n MyApp.Application
dotnet new classlib -n MyApp.Infrastructure
dotnet new webapi -n MyApp.API

dotnet sln add MyApp.Domain MyApp.Application MyApp.Infrastructure MyApp.API

# Enforce Dependency Rule via Project References
dotnet add MyApp.Application reference MyApp.Domain
dotnet add MyApp.Infrastructure reference MyApp.Application
dotnet add MyApp.API reference MyApp.Application MyApp.Infrastructure
```

### Typical Directory Layout
```text
MyApp/
├── src/
│   ├── MyApp.Domain/
│   │   ├── Entities/
│   │   ├── ValueObjects/
│   │   ├── Events/
│   │   └── Exceptions/
│   ├── MyApp.Application/
│   │   ├── Common/
│   │   │   └── Interfaces/
│   │   └── Orders/
│   │       ├── Commands/
│   │       └── Queries/
│   ├── MyApp.Infrastructure/
│   │   ├── Persistence/
│   │   │   ├── AppDbContext.cs
│   │   │   └── Repositories/
│   │   └── Services/
│   └── MyApp.API/
│       ├── Endpoints/ (or Controllers/)
│       ├── Middleware/
│       └── Program.cs
└── tests/
    ├── MyApp.Domain.UnitTests/
    └── MyApp.Application.UnitTests/
```

---

## 4. End-to-End Code Example

### Step 1: Define the Entity in `Domain`
```csharp
// MyApp.Domain/Entities/Order.cs
namespace MyApp.Domain.Entities;

public class Order
{
    public Guid Id { get; private set; } = Guid.NewGuid();
    public Guid CustomerId { get; private set; }
    public DateTime CreatedAtUtc { get; private set; } = DateTime.UtcNow;

    private Order() { }

    public Order(Guid customerId)
    {
        if (customerId == Guid.Empty)
            throw new ArgumentException("Customer ID cannot be empty.", nameof(customerId));

        CustomerId = customerId;
    }
}
```

### Step 2: Define the Interface & Use Case in `Application`
```csharp
// MyApp.Application/Common/Interfaces/IOrderRepository.cs
using MyApp.Domain.Entities;

namespace MyApp.Application.Common.Interfaces;

public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken ct = default);
    Task AddAsync(Order order, CancellationToken ct = default);
}
```

```csharp
// MyApp.Application/Orders/Commands/CreateOrderHandler.cs
using MyApp.Application.Common.Interfaces;
using MyApp.Domain.Entities;

namespace MyApp.Application.Orders.Commands;

public record CreateOrderCommand(Guid CustomerId);

public class CreateOrderHandler(IOrderRepository repository)
{
    public async Task<Guid> HandleAsync(CreateOrderCommand command, CancellationToken ct = default)
    {
        var order = new Order(command.CustomerId);
        await repository.AddAsync(order, ct);
        return order.Id;
    }
}
```

### Step 3: Implement the Interface in `Infrastructure`
```csharp
// MyApp.Infrastructure/Persistence/Repositories/OrderRepository.cs
using MyApp.Application.Common.Interfaces;
using MyApp.Domain.Entities;

namespace MyApp.Infrastructure.Persistence.Repositories;

public class OrderRepository(AppDbContext dbContext) : IOrderRepository
{
    public async Task<Order?> GetByIdAsync(Guid id, CancellationToken ct = default)
        => await dbContext.Orders.FindAsync([id], ct);

    public async Task AddAsync(Order order, CancellationToken ct = default)
    {
        await dbContext.Orders.AddAsync(order, ct);
        await dbContext.SaveChangesAsync(ct);
    }
}
```

### Step 4: Wire Everything Up in `Presentation` (`Program.cs`)
```csharp
// MyApp.API/Program.cs
using MyApp.Application.Common.Interfaces;
using MyApp.Application.Orders.Commands;
using MyApp.Infrastructure.Persistence.Repositories;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<CreateOrderHandler>();

var app = builder.Build();

app.MapPost("/orders", async (CreateOrderCommand command, CreateOrderHandler handler, CancellationToken ct) =>
{
    var orderId = await handler.HandleAsync(command, ct);
    return Results.Created($"/orders/{orderId}", new { Id = orderId });
});

app.Run();
```

---

## 5. Popular Community Templates & References

- **Microsoft eShopOnWeb**: Official reference architecture in the Microsoft .NET Architecture Guide demonstrating Clean Architecture with ASP.NET Core.
- **Ardalis CleanArchitecture**: A widely used `dotnet new` template featuring Domain Events, Specifications, and .NET Aspire support.
- **Jason Taylor CleanArchitecture**: A popular enterprise template focused on CQRS, MediatR, FluentValidation, and EF Core.
