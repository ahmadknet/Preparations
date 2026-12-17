# Dependency Injection (DI) in ASP.NET Core

In ASP.NET Core, **Dependency Injection (DI)** is a built-in, first-class citizen used to achieve Inversion of Control (IoC) between classes and their dependencies. It helps you build loosely coupled, easily testable, and maintainable applications.

Dependency Injection (DI) in ASP.NET Core is a built-in design pattern that passes a class's required objects (dependencies) into it from the outside, rather than having the class create them itself

---

## 1. Service Lifetimes (The Big Three)

When you register a service in the DI container, you must choose how long that service should live.

| Lifetime | How It Works | Best Used For |
| :--- | :--- | :--- |
| **Transient** | A new instance is created **every time it is requested**. | Lightweight, stateless services. |
| **Scoped** | A new instance is created **once per HTTP request** (or per operation connection). | Services that hold state within a request, like Entity Framework's `DbContext`. |
| **Singleton** | A single instance is created **once and lives for the entire application life**. | Caching services, configuration wrappers, or expensive-to-create instances. |

---

## 2. Basic Setup Example

### Step 1: Define the Interface and Implementation

```csharp
public interface IMessageService
{
    string SendMessage(string message);
}

public class EmailMessageService : IMessageService
{
    public string SendMessage(string message) => $"Email sent: {message}";
}
```

### Step 2: Register the Service in `Program.cs`

You register your dependencies in the application builder before the app is built.

```csharp
var builder = WebApplication.CreateBuilder(args);

// Register your service with a specific lifetime (e.g., Transient)
builder.Services.AddTransient<IMessageService, EmailMessageService>();

var app = builder.Build();
```

### Step 3: Inject the Service (Constructor Injection)

ASP.NET Core will automatically provide the `IMessageService` instance whenever this controller is instantiated.

```csharp
using Microsoft.AspNetCore.Mvc;

public class MyApiController : ControllerBase
{
    private readonly IMessageService _messageService;

    // The runtime looks at this constructor and resolves IMessageService automatically
    public MyApiController(IMessageService messageService)
    {
        _messageService = messageService;
    }

    [HttpGet("send")]
    public IActionResult SendNotification()
    {
        var result = _messageService.SendMessage("Hello via DI!");
        return Ok(result);
    }
}
```

---

## 3. Key Rules and Best Practices

* **Avoid Captive Dependencies:** Never inject a short-lived service (like a **Scoped** service) into a long-lived service (like a **Singleton**). The Scoped service will become trapped inside the Singleton and won't dispose properly at the end of an HTTP request, causing subtle memory leaks or data bugs.
* **Constructor Injection is King:** Always prefer constructor injection over pulling services manually.
* **Minimal API Injection:** If you are using Minimal APIs, you can pass dependencies directly as parameters in your route handlers:
  ```csharp
  app.MapGet("/send", (IMessageService messageService) => messageService.SendMessage("Hi!"));
  ```
