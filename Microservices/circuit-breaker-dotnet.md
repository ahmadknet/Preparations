# Circuit Breaker in .NET Microservices

A circuit breaker is a pattern that protects a system when one service keeps failing.

In microservices, services depend on each other. For example, an order service may call a payment service. If the payment service becomes slow, requests start waiting, and the order service can run out of resources. As a result, one small problem can spread across the whole system.

A circuit breaker prevents this. It has three states. In the closed state, requests go through as usual. If too many of them fail, it moves to the open state and rejects requests immediately. After a short break, it becomes half-open and allows a test request. If that request succeeds, the circuit closes again. Otherwise, it stays open.

In .NET Core, I would use Polly, or Microsoft.Extensions.Http.Resilience on .NET 8 and later. I can configure the failure rate, the minimum number of requests and the break duration. I usually combine it with timeouts and retries.

The main challenge is choosing the right settings. If the breaker is too sensitive, it blocks healthy traffic. If it is not sensitive enough, it reacts too late. So, I would monitor it and adjust the values based on real traffic.

Useful phrases from this answer

"As a result, …" explains a consequence.
"Otherwise, …" describes the other possibility.
"The main challenge is …" introduces a trade-off.
"Based on real traffic" means using actual data, not guesses.

Practise it aloud in about 90 seconds, and pause after each paragraph. Use "I usually combine it" only if that matches your experience; if not, say "I would combine it".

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
