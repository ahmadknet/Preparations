# Circuit Breaker in .NET Microservices

A circuit breaker stops calling a failing dependency for a while, so requests **fail fast** instead of piling up, exhausting threads and connections, and cascading the failure to other services.

## States

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure ratio exceeded
    Open --> HalfOpen: break duration elapsed
    HalfOpen --> Closed: trial call succeeds
    HalfOpen --> Open: trial call fails
```

- **Closed:** calls flow normally while failures are tracked.
- **Open:** calls are rejected immediately with `BrokenCircuitException`.
- **Half-open:** a trial call checks whether the dependency has recovered.

## Implementation (.NET 8+)

Use `Microsoft.Extensions.Http.Resilience`, which is built on Polly v8. It replaces the older `Microsoft.Extensions.Http.Polly` package.

```bash
dotnet add package Microsoft.Extensions.Http.Resilience
```

```csharp
builder.Services
    .AddHttpClient<PaymentClient>(c => c.BaseAddress = new Uri("https://payment-service"))
    .AddResilienceHandler("payment", pipeline =>
    {
        // Order matters: the first strategy added is the outermost
        pipeline.AddTimeout(TimeSpan.FromSeconds(10));        // total budget

        var retry = new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            Delay = TimeSpan.FromMilliseconds(200),
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true
        };
        retry.DisableForUnsafeHttpMethods();                  // don't retry POST etc.
        pipeline.AddRetry(retry);

        pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
        {
            FailureRatio = 0.5,                               // open at 50% failures
            MinimumThroughput = 20,                           // with at least 20 calls
            SamplingDuration = TimeSpan.FromSeconds(30),
            BreakDuration = TimeSpan.FromSeconds(15)
        });

        pipeline.AddTimeout(TimeSpan.FromSeconds(2));         // per attempt
    });
```

### Handling the open circuit

```csharp
app.MapGet("/payments/{id}", async (string id, PaymentClient client) =>
{
    try
    {
        return Results.Ok(await client.GetAsync(id));
    }
    catch (BrokenCircuitException)
    {
        return Results.Problem("Payment service unavailable", statusCode: 503);
    }
});
```

If the defaults are enough, `.AddStandardResilienceHandler()` gives you rate limiting, total timeout, retry, circuit breaker and attempt timeout in one line.

## Design Points (Common Interview Follow-ups)

- **Retry vs. breaker:** retry handles brief glitches, while the breaker handles sustained failure. Retries without a breaker can amplify an outage.
- **What counts as failure:** by default, HTTP 5xx, 408, 429, `HttpRequestException` and timeouts. A 400 or 404 doesn't trip the circuit.
- **State is per instance:** with 10 pods, each has its own breaker. For central control, consider a service mesh (Istio, Linkerd) or a gateway.
- **One breaker per dependency:** a failing payment service shouldn't block inventory calls.
- **Fallbacks:** return cached data, queue the work or degrade the feature. Never fake success for critical operations like payments.
- **Observability:** alert on state changes (`OnOpened`, `OnClosed`, or the built-in telemetry).
