# ASP.NET Core Custom Idle Timeout Middleware (30 Minutes)

To log out an idle user after 30 minutes in ASP.NET Core, you can use **built-in Session or Cookie Authentication sliding expiration**, or implement a **custom middleware** that tracks a timestamp in the session or a persistent store (like Redis/Database) for stateless APIs.

While ASP.NET Core's built-in authentication handles sliding expiration automatically, a custom middleware is useful when you need explicit control over custom headers, logging, or forced token invalidation.

---

## Option 1: Custom Middleware with Session (Stateful / MVC / Razor Pages)

This approach tracks the user's last activity timestamp inside the server-side `ISession`.

### 1. Create the Middleware (`IdleTimeoutMiddleware.cs`)

```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.Cookies;

public class IdleTimeoutMiddleware
{
    private readonly RequestDelegate _next;
    private readonly TimeSpan _idleTimeout = TimeSpan.FromMinutes(30);
    private const string LastActivityKey = "LastActivityTime";

    public IdleTimeoutMiddleware(RequestDelegate next)
    {
        _next = next;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        if (context.User.Identity?.IsAuthenticated == true)
        {
            var lastActivityString = context.Session.GetString(LastActivityKey);

            if (!string.IsNullOrEmpty(lastActivityString) &&
                DateTime.TryParse(lastActivityString, out var lastActivity))
            {
                if (DateTime.UtcNow - lastActivity > _idleTimeout)
                {
                    // Clear session and sign out the user
                    context.Session.Clear();
                    await context.SignOutAsync(CookieAuthenticationDefaults.AuthenticationScheme);

                    // Redirect to login or return 401 for API requests
                    context.Response.Redirect("/Account/Login?reason=timeout");
                    return;
                }
            }

            // Update the timestamp on every active request
            context.Session.SetString(LastActivityKey, DateTime.UtcNow.ToString("O"));
        }

        await _next(context);
    }
}
```

### 2. Register in `Program.cs`

Ensure `UseSession()` and `UseAuthentication()` are called **before** your custom middleware.

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDistributedMemoryCache();
builder.Services.AddSession(options =>
{
    // Keep session alive slightly longer than your custom check so it doesn't wipe data prematurely
    options.IdleTimeout = TimeSpan.FromMinutes(35);
    options.Cookie.HttpOnly = true;
    options.Cookie.IsEssential = true;
});

builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.LoginPath = "/Account/Login";
    });

var app = builder.Build();

app.UseRouting();
app.UseSession();         // 1. Must come before middleware
app.UseAuthentication();  // 2. Must come before middleware
app.UseAuthorization();

app.UseMiddleware<IdleTimeoutMiddleware>(); // 3. Your custom middleware

app.MapControllers();
app.Run();
```

---

## Option 2: Custom Middleware for Stateless JWT Web APIs (Using Redis / `IDistributedCache`)

In JWT-based APIs, you cannot "log out" a stateless token without tracking state on the server. Use `IDistributedCache` (e.g., Redis) to store the user's last active time using their unique identifier (`sub` or `NameIdentifier` claim) or JWT ID (`jti`).

```csharp
using Microsoft.Extensions.Caching.Distributed;
using System.Security.Claims;

public class JwtIdleTimeoutMiddleware
{
    private readonly RequestDelegate _next;
    private readonly IDistributedCache _cache;
    private readonly TimeSpan _idleTimeout = TimeSpan.FromMinutes(30);

    public JwtIdleTimeoutMiddleware(RequestDelegate next, IDistributedCache cache)
    {
        _next = next;
        _cache = cache;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        if (context.User.Identity?.IsAuthenticated == true)
        {
            var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);
            if (!string.IsNullOrEmpty(userId))
            {
                var cacheKey = $"UserActivity:{userId}";
                var lastActivityBytes = await _cache.GetAsync(cacheKey);

                if (lastActivityBytes == null)
                {
                    // Key expired in Redis (meaning > 30 mins passed) or user never initialized
                    context.Response.StatusCode = StatusCodes.Status401Unauthorized;
                    await context.Response.WriteAsJsonAsync(new { message = "Session expired due to inactivity." });
                    return;
                }

                // Reset the 30-minute sliding expiration in Redis on every valid request
                await _cache.SetStringAsync(
                    cacheKey,
                    DateTime.UtcNow.ToString("O"),
                    new DistributedCacheEntryOptions
                    {
                        SlidingExpiration = _idleTimeout
                    });
            }
        }

        await _next(context);
    }
}
```

> **Note:** With this approach, make sure to set the initial `UserActivity:{userId}` key in Redis when the user successfully logs in.

---

## Built-in Alternative (Recommended for Cookie Auth)

If you are using standard Cookie Authentication and do not need custom logging or side effects on timeout, you can skip custom middleware entirely and configure **Sliding Expiration** directly:

```csharp
builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.ExpireTimeSpan = TimeSpan.FromMinutes(30);
        options.SlidingExpiration = true; // Resets the 30-min timer if user is active past halfway (15 mins)
    });
```
