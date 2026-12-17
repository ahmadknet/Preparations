# ASP.NET Core Filters

**ASP.NET Core filters** allow you to run code before or after specific stages in the request processing pipeline, making them ideal for handling cross-cutting concerns like logging, caching, authorization, and exception handling.

Instead of repeating code across multiple actions or controllers, filters let you isolate this logic and apply it globally, per-controller, or per-action.

---

## The Filter Pipeline Order

Filters run within the **ASP.NET Core action invocation pipeline**. They execute in a precise sequence based on their type:

1. **Authorization Filters**: Run first to determine if the user is authorized for the request.
2. **Resource Filters**: Run after authorization. They are great for caching because they can short-circuit the rest of the pipeline if a cached response exists.
3. **Action Filters**: Run immediately before and after an individual action method executes. They can manipulate the arguments passed to the action or the result returned.
4. **Exception Filters**: Run only if an unhandled exception is thrown during the creation of the controller, model binding, action execution, or action filters.
5. **Result Filters**: Run immediately before and after the action result (e.g., rendering a view or returning JSON) executes.

---

## Comparison of Filter Types

| Filter Type | Interface | Best Used For |
| :--- | :--- | :--- |
| **Authorization** | `IAuthorizationFilter` | Checking user permissions and roles. |
| **Resource** | `IResourceFilter` | Model binding alteration, performance tracking, and response caching. |
| **Action** | `IActionFilter` | Validating model state, logging execution time, or inspecting inputs. |
| **Exception** | `IExceptionFilter` | Catching specific unhandled errors and formatting error responses. |
| **Result** | `IResultFilter` | Modifying the HTTP headers or formatting the final API response. |

---

## How to Implement and Apply a Filter

You can create a custom filter by implementing the corresponding interface or inheriting from a built-in helper class like `ActionFilterAttribute`.

### 1. Define the Custom Filter

```csharp
using Microsoft.AspNetCore.Mvc.Filters;
using System.Diagnostics;

public class LogExecutionTimeFilter : IActionFilter
{
    private Stopwatch _stopwatch;

    public void OnActionExecuting(ActionExecutingContext context)
    {
        // Code runs BEFORE the action executes
        _stopwatch = Stopwatch.StartNew();
    }

    public void OnActionExecuted(ActionExecutedContext context)
    {
        // Code runs AFTER the action executes
        _stopwatch.Stop();
        Console.WriteLine($"Action took {_stopwatch.ElapsedMilliseconds} ms");
    }
}
```

### 2. Register the Filter

You can apply filters at three different levels of scope:

* **Global Scope** (Applies to all actions):
  ```csharp
  builder.Services.AddControllers(options =>
  {
      options.Filters.Add<LogExecutionTimeFilter>();
  });
  ```

* **Controller/Action Scope via Attributes**: If your filter inherits from `ActionFilterAttribute`, you can decorate your controllers directly:
  ```csharp
  [ServiceFilter(typeof(LogExecutionTimeFilter))] // If registered in DI
  public class HomeController : Controller
  {
      public IActionResult Index() => View();
  }
  ```
