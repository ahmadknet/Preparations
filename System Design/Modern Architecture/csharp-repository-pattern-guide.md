# Repository Pattern in C#

The **Repository Pattern** in C# is a design pattern that creates an abstraction layer between your business logic and data access logic. It acts like an in-memory collection interface, allowing the application to query and persist entities without knowing whether the underlying data comes from SQL Server, an external API, or an in-memory store.

---

## 1. Core Components & Code Example

A standard implementation consists of an **Entity**, a **Repository Interface** (in your domain/application layer), and a **Concrete Implementation** (in your infrastructure/data layer).

### Step 1: Define the Interface

```csharp
public interface IProductRepository
{
    Task<Product?> GetByIdAsync(int id, CancellationToken ct = default);
    Task<IEnumerable<Product>> GetAllAsync(CancellationToken ct = default);
    Task AddAsync(Product product, CancellationToken ct = default);
    void Update(Product product);
    void Delete(Product product);
}
```

### Step 2: Implement the Repository (with EF Core)

```csharp
public class ProductRepository(AppDbContext context) : IProductRepository
{
    public async Task<Product?> GetByIdAsync(int id, CancellationToken ct = default)
        => await context.Products.FindAsync([id], ct);

    public async Task<IEnumerable<Product>> GetAllAsync(CancellationToken ct = default)
        => await context.Products.AsNoTracking().ToListAsync(ct);

    public async Task AddAsync(Product product, CancellationToken ct = default)
        => await context.Products.AddAsync(product, ct);

    public void Update(Product product)
        => context.Products.Update(product);

    public void Delete(Product product)
        => context.Products.Remove(product);
}
```

### Step 3: Register in Dependency Injection (`Program.cs`)

```csharp
builder.Services.AddScoped<IProductRepository, ProductRepository>();
```

> **Note:** Use `AddScoped` so the repository shares the same lifetime as `DbContext`.

---

## 2. Generic vs. Specific Repositories

| Approach | How It Works | Best For |
| :--- | :--- | :--- |
| **Specific Repository** (`IProductRepository`) | Tailored methods per entity (e.g., `GetLowStockProductsAsync()`). | Complex domain queries, Clean Architecture, and DDD aggregate roots. |
| **Generic Repository** (`IRepository<T>`) | Single class handling basic CRUD (`Get`, `Add`, `Delete`) for any entity `T`. | Reducing boilerplate in simple CRUD apps or combining with specific repositories via inheritance. |

---

## 3. When to Use It (and When to Skip It)

In modern .NET, Entity Framework Core's `DbContext` already implements the **Unit of Work** pattern, and each `DbSet<T>` acts as a **Repository**. Its main value is establishing a clean boundary when switching data sources or isolating domain logic.

### Use it when:
* You follow **Clean Architecture** or **Domain-Driven Design (DDD)** and want to keep ORM dependencies out of your core domain layer.
* You use micro-ORMs like **Dapper** or raw ADO.NET and need to encapsulate SQL queries.
* You aggregate data from multiple sources (e.g., a database and a third-party REST API) behind one unified interface.

### Skip it when:
* You are building a straightforward CRUD API backed solely by EF Core—wrapping `DbSet<T>` in a generic repository often adds unnecessary boilerplate without real benefit.
