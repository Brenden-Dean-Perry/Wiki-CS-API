# Running an API in production

[← Web APIs](../README.md) | [Previous: Securing an API](08-Securing-an-API.md) | [Next: Glossary →](10-Glossary.md)

An API that works on your machine still has to be understood by other developers, survive heavy traffic, and tell you when something breaks.

You don't need all of this on day one. Start with documentation, integration tests, timeouts, and logs. Add the rest as traffic and the number of users grow.

## Documentation with OpenAPI

**OpenAPI** is a standard format, in JSON or YAML, for describing an HTTP API: its endpoints, inputs, outputs, and errors. **Swagger** is the older name, and survives in tools such as Swagger UI.

A shortened example:

```yaml
openapi: 3.1.0
info: { title: Books, version: "1.0" }
paths:
  /books/{id}:
    get:
      parameters:
        - { name: id, in: path, required: true, schema: { type: integer } }
      responses:
        "200": { description: The book }
        "404": { description: No such book }
```

Because software can read it, one file can produce documentation pages, client libraries, test cases, and fake servers.

| Approach | How it works | Best when |
| --- | --- | --- |
| **Code first** | The framework generates the file from your code | One team owns both sides |
| **Design first** | You agree on the file, then write the code | Several teams need to start at once |

FastAPI serves the file at `/openapi.json` by default. In ASP.NET Core, add the `Microsoft.AspNetCore.OpenApi` package:

```csharp
builder.Services.AddOpenApi();

var app = builder.Build();
app.MapOpenApi(); // served at /openapi/v1.json
```

This gives you the file only. For an interactive page, add a UI such as Scalar or Swagger UI.

Generated files list what exists. People also need a quick-start example, how to sign in, the error format, and the rate limits.

## Testing

| Kind | What it checks | Speed |
| --- | --- | --- |
| **Unit** | Business rules, with no HTTP | Very fast |
| **Integration** | A real request through routing, validation, and your handler | Fast |
| **Contract** | The API still matches what its clients expect | Fast |
| **Load** | Behavior under heavy traffic | Slow |

Integration tests are especially useful for APIs, because many bugs are in the wiring: a wrong route, a missing authorization rule, or a renamed JSON field.

In .NET, `WebApplicationFactory`, from the `Microsoft.AspNetCore.Mvc.Testing` package, runs the whole app in memory. It works for minimal APIs too:

```csharp
public class BookTests(WebApplicationFactory<Program> factory)
    : IClassFixture<WebApplicationFactory<Program>>
{
    [Fact]
    public async Task Missing_book_returns_404()
    {
        var client = factory.CreateClient();
        var response = await client.GetAsync("/books/99");
        Assert.Equal(HttpStatusCode.NotFound, response.StatusCode);
    }
}
```

For trying requests by hand, use `curl`, Postman, Bruno, or `.http` files in Visual Studio and VS Code.

## Rate limiting

A **rate limit** caps how many requests a caller can make in a period. It protects you from abuse, and also from a customer's accidental endless loop.

ASP.NET Core has it built in:

```csharp
using System.Threading.RateLimiting;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
        RateLimitPartition.GetFixedWindowLimiter(
            context.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 3,
                Window = TimeSpan.FromMinutes(1)
            }));
    options.OnRejected = (context, _) =>
    {
        if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var wait))
            context.HttpContext.Response.Headers.RetryAfter = $"{Math.Ceiling(wait.TotalSeconds)}";
        return ValueTask.CompletedTask;
    };
});

var app = builder.Build();
app.UseRateLimiter();
app.MapGet("/", () => "Hello");
app.Run();

// Five quick requests: 200 200 200 429 429
```

This is a **fixed window** limit: 3 requests per minute, then the count starts again. The number is low so that you can see it work.

- Set `RejectionStatusCode`, because the default is `503`, which blames the server.
- The **partition** decides who shares a limit. This example uses the IP address, but a whole office can share one, so prefer the user id or API key when you have it. Behind a proxy, every request can appear to come from the proxy's address.
- Counts live in each server's memory. With three servers, callers get up to three times the limit. For a shared limit, enforce it in a gateway or a shared store.

The `OnRejected` part sends a `Retry-After` header, which tells clients how many seconds to wait.

## Timeouts, retries, and circuit breakers

Your API probably calls other APIs, and they will sometimes fail.

- **Timeout**: give up after a set time. Without one, requests waiting on a slow service pile up until your API stops responding too.
- **Retry with exponential backoff and jitter**: wait longer after each failure, such as 1, 2, then 4 seconds. **Jitter** adds a random amount, so that thousands of clients don't all retry at the same instant and knock the service over again.
- **Circuit breaker**: after repeated failures, stop calling for a while and fail immediately. It works like the breaker in a fuse box.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Too many failures
    Open --> HalfOpen: Wait time ends
    HalfOpen --> Closed: Test call works
    HalfOpen --> Open: Test call fails
```

In the **closed** state calls go through, as current flows through a closed electrical circuit. **Open** means calls are blocked.

Retry only temporary failures, such as timeouts, `429`, and `503`, and only when the request is [safe to repeat](04-Designing-a-REST-API.md#safe-retries-for-post). In .NET, the `Microsoft.Extensions.Http.Resilience` package adds all three to `HttpClient`:

```csharp
builder.Services.AddHttpClient("payments")
    .AddStandardResilienceHandler(options =>
        options.Retry.DisableForUnsafeHttpMethods());
```

**Don't leave out the last line without thinking about it.** By default the handler retries every method, including `POST`, so a slow payment could be sent twice.

## Caching

The fastest request is one you don't have to process. HTTP has caching built in:

```http
GET /books/1
→ 200 OK
  Cache-Control: private, max-age=60
  ETag: "v7"

(after 60 seconds)
GET /books/1
If-None-Match: "v7"
→ 304 Not Modified    (no body: your copy is still good)
```

| Directive | Meaning |
| --- | --- |
| `max-age=60` | Reuse this for 60 seconds without asking |
| `private` | Only the user's own browser may store it |
| `public` | Shared caches, such as a CDN (servers around the world that keep copies close to users), may store it too |
| `no-cache` | It may be stored, but check with the server before each use |
| `no-store` | Don't store it at all |

`no-cache` is widely misread as "don't cache". For sensitive data, use `no-store`. Marking personal data `public` can show one user's data to another.

## API gateways

An **API gateway** sits in front of several services and handles shared work: routing, TLS, authentication, rate limits, and logging.

```mermaid
flowchart LR
    C[Clients] --> G[API gateway]
    G --> B[Books service]
    G --> O[Orders service]
    G --> U[Users service]
```

Examples are Azure API Management, Amazon API Gateway, Kong, and YARP, a .NET library for building your own. A gateway adds another hop and another thing that can fail, so a single API rarely needs one. Services should still check authorization themselves, because only they know who owns which record.

## Knowing what is happening

**Observability** means being able to work out what a system is doing from what it reports.

| Signal | Answers | Example |
| --- | --- | --- |
| **Logs** | What happened? | `Order 91 failed: card declined` |
| **Metrics** | How much, and how fast? | 2% of requests failed in the last 5 minutes |
| **Traces** | Where did the time go? | 480 ms of a 500 ms request was one SQL query |

**OpenTelemetry** is the common standard for collecting all three, with libraries for .NET, Python, and most other languages.

Watch request rate, error rate, and **latency** (how long requests take). For latency, use **percentiles** instead of the average. If 98 requests take 50 ms and 2 take 5 seconds, the average is 149 ms, which describes nobody's experience. The 99th percentile (p99) is 5 seconds, and that shows the problem.

Add a **health check** endpoint, such as `/health`, so that a **load balancer** (a server that spreads requests over several copies of your API) can stop sending traffic to a failing server.

## Launch checklist

- [ ] Documentation covers sign-in, errors, and limits, with a working example
- [ ] Integration tests cover success, bad input, and unauthorized access
- [ ] Rate limits return `429` with `Retry-After`
- [ ] Every outgoing call has a timeout
- [ ] Caching rules are set deliberately, with `no-store` for sensitive data
- [ ] Error rate and p99 latency trigger alerts
- [ ] The [design](04-Designing-a-REST-API.md#design-checklist) and [security](08-Securing-an-API.md#security-checklist) checklists are done
