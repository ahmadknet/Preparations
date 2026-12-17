# Middleware in ASP.NET Core

In ASP.NET Core, **middleware is software assembled into an application pipeline to handle HTTP requests and responses**. Each component chooses whether to pass the request to the next component in the pipeline, and can perform actions before and after the next component is invoked.

Think of it like an assembly line: an incoming HTTP request travels down a sequence of workers (middleware). Each worker inspects, modifies, or acts on it before passing it to the next. On the way back out, the response travels through the exact same line in reverse order.

---

## Core Concepts

* **Request Pipeline:** The bidirectional chain of middleware configured in `Program.cs`.
* **The `next` Delegate:** A reference to the next middleware component. If you don't call `next()`, you break the chain.
* **Short-Circuiting:** When a middleware handles a request and decides *not* to call the next middleware, stopping the pipeline (e.g., serving a static file directly or rejecting an unauthenticated request).
* **Terminal Middleware:** The final middleware in the pipeline that produces the response and has no `next` delegate to call (often configured using `app.Run`).

---

## The 3 Ways to Configure Middleware

You can define middleware inline inside `Program.cs` or as standalone classes.

### 1. `app.Use` (Inline Chaining)
Allows you to execute logic, pass control to the next delegate, and handle logic *after* the response is generated.

```csharp
app.Use(async (context, next) =>
{
    // 1. Logic BEFORE the next middleware (e.g., Log incoming request)
    Console.WriteLine($"Request: {context.Request.Path}");

    await next(context); // Pass execution to the next middleware

    // 2. Logic AFTER the next middleware (e.g., Log outgoing response)
    Console.WriteLine($"Response Status: {context.Response.StatusCode}");
});
```

### 2. `app.Run` (Terminal)
Used to end the pipeline. It does not accept a `next` delegate and effectively short-circuits further execution.

```csharp
app.Run(async context =>
{
    await context.Response.WriteAsync("Hello from the end of the line!");
});
```

### 3. Custom Middleware Class (Convention-Based)
For reusable, clean architecture, build a dedicated class. It requires a `RequestDelegate` in the constructor and an `InvokeAsync` method.

```csharp
public class CustomLoggingMiddleware
{
    private readonly RequestDelegate _next;

    public CustomLoggingMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        // Custom logic before
        await _next(context);
        // Custom logic after
    }
}

// Register it in Program.cs
app.UseMiddleware<CustomLoggingMiddleware>();
```

---

## The Critical Importance of Order

Middleware components execute **strictly in the order they are registered** in your code. If you arrange them incorrectly, your application will break or introduce severe security vulnerabilities.

For example, placing `UseAuthorization()` *before* `UseAuthentication()` will result in authorization checks failing silently because the user's identity hasn't been established yet.

A standard, recommended pipeline layout looks like this:

| Order | Middleware Method | Purpose |
| :--- | :--- | :--- |
| **1** | `app.UseExceptionHandler()` | Catches unhandled errors globally from later components. |
| **2** | `app.UseHttpsRedirection()` | Automatically redirects HTTP traffic to HTTPS. |
| **3** | `app.UseStaticFiles()` | Serves images, CSS, and JS, short-circuiting immediately. |
| **4** | `app.UseRouting()` | Matches the incoming request URL to a specific endpoint. |
| **5** | `app.UseCors()` | Handles Cross-Origin Resource Sharing security rules. |
| **6** | `app.UseAuthentication()` | Identifies *who* the user is. |
| **7** | `app.UseAuthorization()` | Determines *what* the user is allowed to do. |
| **8** | `app.MapControllers()` / `app.MapRazorPages()` | Executes the actual endpoint logic (your Controller or page action). |

---

## Middleware vs. Filters

| Feature | Middleware | Filters |
| :--- | :--- | :--- |
| **Scope** | Cross-cutting concern for **every single request** (even static assets). | Specific to **MVC / Web API Actions** and endpoint routes. |
| **Context** | Operates strictly on HTTP primitives via `HttpContext`. | Has rich MVC knowledge (ModelState, ActionArguments, User Routing). |
| **Best Used For** | Logging, Authentication, CORS, Response Compression. | Model validation, Action-specific caching, Custom authorization rules. |
