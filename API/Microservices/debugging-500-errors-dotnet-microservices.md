# Debugging a 500 Error in a .NET Core Microservice

A 500 only says that something failed on the server, so first **find the failing service and exception**, then fix the cause.

## 1. Scope the problem

- Check whether it affects all requests or only some (one endpoint, tenant, payload or instance), and when it started.
- Correlate that with recent deployments, config changes, DB migrations or certificate and secret rotations.
- If a release caused it, roll back first and investigate afterwards.

## 2. Trace the request

- Take the trace ID or correlation ID and follow it across services using OpenTelemetry, Application Insights, Jaeger, or Serilog with Seq or ELK.
- The service returning 500 is often not the one at fault. Find the first failing span.

## 3. Read the exception and inspect the service

- Look at the stack trace, inner exception and structured logs.
- Check health endpoints, pod restarts, CPU, memory and connection pools (`kubectl logs`, `kubectl describe pod`).

## 4. Check the usual causes

| Area | What to look for |
|---|---|
| Code | Null references, serialization errors, DI lifetime mistakes (scoped service used inside a singleton) |
| Database | Timeouts, deadlocks, pool exhaustion, schema that doesn't match the code |
| Downstream calls | Timeouts, failed auth, unhandled errors from another service |
| Configuration | Missing environment variable, connection string or secret |
| Resources | Thread pool starvation from `.Result` or `.Wait()`, memory leaks, socket exhaustion from creating `HttpClient` per request |

## 5. Reproduce and fix

1. Reproduce with the same payload in a lower environment.
2. Write a failing test.
3. Fix it and deploy through the pipeline (canary if possible).
4. Confirm the error rate drops.

## 6. Prevent it happening again

Add global exception handling (.NET 8 or later) that logs details and returns safe `ProblemDetails`:

```csharp
public class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext context, Exception ex, CancellationToken ct)
    {
        logger.LogError(ex, "Unhandled error. TraceId: {TraceId}",
            context.TraceIdentifier);

        await Results.Problem(
            statusCode: 500,
            title: "An unexpected error occurred",
            extensions: new Dictionary<string, object?>
            {
                ["traceId"] = context.TraceIdentifier
            }).ExecuteAsync(context);

        return true;
    }
}

// Program.cs
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();
app.UseExceptionHandler();
```

Also:

- Add timeouts, retries with backoff (idempotent calls only) and circuit breakers using Polly or `Microsoft.Extensions.Http.Resilience`.
- Set alerts on error rate and latency.
- Add health checks.

## Short interview answer

> "First I check the impact and any recent changes, and roll back if a release caused it. Then I use the correlation ID and distributed tracing to find the service where the failure started. I check its logs, exception, dependencies and resources, reproduce the issue, fix it with a test, and add monitoring or resilience so we catch or prevent it next time."

**Tip:** Add one real incident you solved: symptom, root cause, fix and result.
