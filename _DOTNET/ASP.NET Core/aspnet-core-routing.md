# ASP.NET Core Routing

**ASP.NET Core Routing** is the mechanism responsible for mapping incoming HTTP requests to executable endpoints, such as Controller actions, Minimal API endpoints, or Razor Pages. It works via a middleware pipeline framework known as **Endpoint Routing**.

---

## How Endpoint Routing Works

Endpoint routing decouples the route matching process from the ultimate execution of the endpoint. It operates via two main pieces of middleware configured in your `Program.cs` file:

* **`UseRouting()`**: Matches the incoming HTTP request's URL and method against the application's defined route templates. Once matched, it selects an endpoint and attaches it to the request context.
* **`UseEndpoints()` (or implicit execution)**: Executes the endpoint that was selected by `UseRouting`. Middlewares placed between these two calls can inspect or modify the chosen endpoint (e.g., authorization).

---

## 1. Attribute Routing (Recommended for APIs and REST)

Attribute routing uses C# attributes directly on your controllers or action methods to define the route templates. This keeps route definitions next to the code that handles them.

```csharp
[ApiController]
[Route("api/[controller]")] // Matches: api/products
public class ProductsController : ControllerBase
{
    // Matches GET: api/products/5
    [HttpGet("{id}")]
    public IActionResult GetProductById(int id)
    {
        return Ok(new { Id = id, Name = "Widget" });
    }
}
```

---

## 2. Conventional Routing (Recommended for MVC with Views)

Conventional routing establishes a global URL pattern scheme that applies across the entire application. It is defined in `Program.cs` and maps URLs based on a controller, action, and optional parameters.

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// Defines the default convention: /Controller/Action/Id
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.Run();
```

---

## 3. Minimal API Routing

Introduced in recent versions of .NET, Minimal APIs allow you to declare endpoints fluently in your `Program.cs` without the overhead of full controllers.

```csharp
app.MapGet("/todos/{id}", (int id) => $"Fetching TODO item {id}");
app.MapPost("/todos", (Todo task) => Results.Created($"/todos/{task.Id}", task));
```

---

## Route Constraints and Defaults

You can refine route matching by applying **constraints** (which restrict parameters to specific data types or regex patterns) and **defaults** directly within the template string:

* **Data Types:** `"{id:int}"` ensures the segment must be an integer.
* **Length & Ranges:** `"{username:minlength(3)}"` or `"{age:range(18,99)}"` bounds the inputs.
* **Optional Parameters:** `"{id?}"` makes the parameter optional.
* **Default Values:** `"{category=general}"` provides a fallback value if the segment is omitted.
