# How responses arrive

[← Web APIs](../README.md) | [Previous: Designing a REST API](04-Designing-a-REST-API.md) | [Next: APIs in .NET →](06-APIs-in-DotNet.md)

So far, every example has worked the same way: send a request, wait, and get one complete answer. That is the right default. It stops working well when the answer takes minutes, arrives piece by piece, or isn't ready until some later event.

Two questions separate the patterns on this page:

1. **Does the client wait on the connection for the result, or get it later?**
2. **Does the result arrive all at once, or in pieces?**

Think of a restaurant again. You can wait at the counter for your whole order (request and response), have dishes brought as each is ready (streaming), or take a buzzer and sit down (accept now, collect later).

## The patterns at a glance

| Pattern | What happens | Good for |
| --- | --- | --- |
| [Request and response](#request-and-response) | One request, one complete reply | Anything that finishes in a second or two |
| [Streaming response](#streaming-a-response) | One request, and the reply arrives in pieces | AI text, large exports, live progress |
| [Accept, then poll](#accept-now-collect-later) | The server says "accepted", and the client checks back | Jobs that take from many seconds to hours |
| [Accept, then callback](#callbacks-instead-of-polling) | The server says "accepted", then calls the client's URL | The same jobs, when the client is a server |
| [Streaming upload](#streaming-a-request) | The request body arrives in pieces | Large files |
| [Two-way stream](03-Choosing-an-API-Style.md#websocket) | Both sides send whenever they like | Chat, games, voice |

```mermaid
flowchart TD
    A{Done within<br/>a second or two?} -->|Yes| RR[Request and response]
    A -->|No| B{Is a partial result<br/>useful?}
    B -->|Yes| ST[Streaming response]
    B -->|No| C{Can the server call<br/>the client's URL?}
    C -->|Yes| CB[Accept, then callback]
    C -->|No| PO[Accept, then poll]
```

The one-to-two-second line is a rule of thumb about people's patience, not a technical limit.

## Request and response

This is the pattern from [How web APIs work](01-How-Web-APIs-Work.md). For a `POST`, the client sends data and receives the outcome in the same exchange:

```http
POST /books   {"title":"Refactoring","price":47.50}
→ 201 Created
  Location: /books/2
  {"id":2,"title":"Refactoring","price":47.50}
```

What a `POST` should send back depends on what the client needs next:

| Reply | When |
| --- | --- |
| `201` with the new object | The usual choice. It saves the client a second request to learn the id |
| `201` with only a `Location` header | The object is large, or the client rarely needs it |
| `200` with a result | The `POST` ran an action, such as a price calculation, and stored nothing new |
| `204` | It worked, and there is nothing to say |
| `202` | The work hasn't finished yet. See [Accept now, collect later](#accept-now-collect-later) |

This pattern is called **synchronous** from the client's point of view, because the result comes back within the same call. That is separate from `async` and `await` in your code. An `async` handler frees a server thread while it waits, but the client waits just as long.

## Streaming a response

Normally the server **buffers**: it builds the whole reply, then sends it. When **streaming**, it sends each piece as soon as the piece is ready, over the same connection.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: Buffered
    C->>S: GET /books/buffered
    S->>S: Find all three books, 3 s
    S-->>C: All three books
    Note over C,S: Streamed
    C->>S: GET /books/streamed
    S-->>C: Book 1, after 1 s
    S-->>C: Book 2, after 2 s
    S-->>C: Book 3, after 3 s
```

The total time is the same. What improves is the **time to first byte**, which is how long the client waits before anything arrives. The server also saves memory, because it never holds the full result.

### A streaming API in C#

`FindBooks` stands in for slow work that produces results one at a time:

```csharp
using System.Runtime.CompilerServices;

var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// Buffered: collect everything, then reply
app.MapGet("/books/buffered", async (CancellationToken ct) =>
{
    var all = new List<Book>();
    await foreach (var book in FindBooks(ct)) all.Add(book);
    return all;
});

// Streamed: reply with each book as it is found
app.MapGet("/books/streamed", (CancellationToken ct) => FindBooks(ct));

// POST a question, and receive the answer as a stream of events
app.MapPost("/answers", (Question question, CancellationToken ct) =>
    TypedResults.ServerSentEvents(Answer(question, ct)));

app.Run();

static async IAsyncEnumerable<Book> FindBooks(
    [EnumeratorCancellation] CancellationToken ct = default)
{
    string[] titles = ["Clean Code", "Refactoring", "Design Patterns"];
    for (var i = 0; i < titles.Length; i++)
    {
        await Task.Delay(1000, ct);
        yield return new Book(i + 1, titles[i]);
    }
}

static async IAsyncEnumerable<string> Answer(
    Question question, [EnumeratorCancellation] CancellationToken ct = default)
{
    foreach (var word in $"You asked: {question.Text}".Split(' '))
    {
        await Task.Delay(200, ct);
        yield return word;
    }
}

record Book(int Id, string Title);
record Question(string Text);
```

- **`IAsyncEnumerable<T>`** is a sequence whose items arrive over time. ASP.NET Core writes each one to the response as it appears.
- **`yield return`** hands over one item, then carries on from the same place when the next is wanted.
- **`CancellationToken ct`** is triggered when the client disconnects. Pass it along, or the server keeps working for someone who has left.

Measured on one machine, rounded:

```text
                  first data   finished
/books/buffered      3.0 s       3.0 s
/books/streamed      1.0 s       3.0 s
```

You can watch it happen with `curl -N`, which turns off curl's own buffering. The [Python page](07-APIs-in-Python.md#streaming) shows the same idea in FastAPI.

### Choosing a stream format

| Format | On the wire | Use it when |
| --- | --- | --- |
| **JSON array** | `[{...},{...}]` | Clients want ordinary JSON. Most JSON parsers need the closing `]`, so many clients still wait for the end |
| **JSON Lines** (also NDJSON) | One JSON object per line | Programs process each item as it arrives |
| **Server-Sent Events** | `data: ...` and a blank line | A browser is listening, or you want event names and ids |
| **Raw bytes** | The file itself | Downloads, audio, and video |

The first row is a common trap. The server streams correctly, but the client calls `response.json()`, which waits for everything, so nothing appears to have improved. **Both ends have to stream.**

### POST, then receive a stream

AI chat APIs commonly work this way: you `POST` a prompt, and the words come back as they are generated. It is still one request and one response. The response just takes a while to finish.

```http
POST /answers   {"text":"What is an API?"}
→ 200 OK
  Content-Type: text/event-stream

  data: You

  data: asked:

  data: What
  ...
```

The browser's built-in `EventSource` can only send `GET` requests, so for a `POST` you read the stream with `fetch`:

```javascript
const response = await fetch("/answers", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ text: "What is an API?" })
});

const reader = response.body.pipeThrough(new TextDecoderStream()).getReader();
let buffer = "";
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buffer += value;
  const events = buffer.split("\n\n");
  buffer = events.pop(); // the last piece may be incomplete
  for (const event of events) {
    console.log(event.replace("data: ", ""));
  }
}
// You
// asked:
// What
// is
// an
// API?
```

The `buffer` matters because network chunks don't line up with your events. One chunk may hold two events, or half of one. This parser handles only single-line `data:` fields, so use a library for the full format.

An alternative is to split it in two: `POST /answers` returns an id, and `GET /answers/7/events` streams the result. That takes an extra request, but `EventSource` then works, and a client that loses its connection can come back to the same answer.

### What changes when you stream

- **The status code goes first.** By the time something fails halfway, the client already has `200 OK`, and you can't take it back. Send an error as an event in the stream, and send a clear "finished" event at the end, so that the client can tell a complete stream from a broken one.
- **Dropped connections need a plan.** With SSE, you can give each event an `id`. A browser's `EventSource` reconnects by itself and sends the last id it saw in a `Last-Event-ID` header. Your server has to use it to resume. Nothing is replayed automatically.
- **Something in the middle may buffer.** Proxies, gateways, and compression can collect your pieces and deliver them together. If streaming works on your machine but not in production, check those first.
- **Idle connections get closed.** Many proxies drop a connection that has been quiet for a while, often about a minute. Send a small **heartbeat** message during long gaps.
- **A slow client slows the producer.** If the client reads slowly, writes to it start to wait. This is called **backpressure**, and it is useful, because it stops unsent data from piling up in memory.

Under the hood, HTTP/1.1 does this with **chunked transfer encoding**, where each piece is sent with its size and no total length is given. HTTP/2 and HTTP/3 split every body into frames anyway. Your framework handles either.

## Accept now, collect later

Some work takes too long to hold a connection open: building a yearly report, converting a video. If the connection drops at minute nine, the client has nothing to show for it.

Instead, the server accepts the job, replies at once, and does the work in the background. This is the **asynchronous request-reply** pattern.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as API
    participant W as Background worker
    C->>S: POST /reports
    S->>W: Queue job 1
    S-->>C: 202 Accepted, Location /reports/jobs/1
    C->>S: GET /reports/jobs/1
    S-->>C: 200, status running
    W->>S: Job 1 finished
    C->>S: GET /reports/jobs/1
    S-->>C: 200, status done, with a link
    C->>S: GET /reports/1
    S-->>C: The report
```

In C#, with an in-memory queue:

```csharp
using System.Collections.Concurrent;
using System.Threading.Channels;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton(Channel.CreateBounded<int>(100));
builder.Services.AddSingleton<ConcurrentDictionary<int, string>>();
builder.Services.AddHostedService<ReportWorker>();
var app = builder.Build();

var lastId = 0;

app.MapPost("/reports", (Channel<int> queue, ConcurrentDictionary<int, string> jobs) =>
{
    var id = Interlocked.Increment(ref lastId);
    jobs[id] = "queued";
    if (!queue.Writer.TryWrite(id))
    {
        jobs.TryRemove(id, out _);
        return Results.StatusCode(503); // the queue is full
    }
    return Results.Accepted($"/reports/jobs/{id}", new { id, status = "queued" });
});

app.MapGet("/reports/jobs/{id:int}", (int id, ConcurrentDictionary<int, string> jobs) =>
    jobs.TryGetValue(id, out var status)
        ? Results.Ok(new { id, status, result = status == "done" ? $"/reports/{id}" : null })
        : Results.NotFound());

app.Run();

class ReportWorker(Channel<int> queue, ConcurrentDictionary<int, string> jobs)
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var id in queue.Reader.ReadAllAsync(stoppingToken))
        {
            jobs[id] = "running";
            await Task.Delay(2000, stoppingToken); // stands in for the real work
            jobs[id] = "done";
        }
    }
}
```

```http
POST /reports
→ 202 Accepted
  Location: /reports/jobs/1
  {"id":1,"status":"queued"}

GET /reports/jobs/1
→ 200 OK
  {"id":1,"status":"running","result":null}

GET /reports/jobs/1      (two seconds later)
→ 200 OK
  {"id":1,"status":"done","result":"/reports/1"}
```

`Channel` is .NET's built-in queue for passing work between tasks. To keep the example short, it leaves out the endpoint that returns the finished report.

Three details to get right:

- **The status check returns `200` even if the job failed.** The status request itself worked. Report the failure in the body, as `"status": "failed"` with a reason.
- **Tell clients how often to ask.** A `Retry-After: 5` header on the status response suggests a pace, so nobody polls 20 times a second.
- **Keep jobs somewhere durable.** This example loses every job when the server restarts, and the status exists on only one server. In production, use a database or a message queue, and expect that a job may sometimes run twice.

A `202` with no way to check the outcome is called **fire and forget**. It suits work where losing one item is acceptable, such as usage statistics. For anything the client cares about, give it a status URL.

### Callbacks instead of polling

If the client is itself a server, it can supply a URL, and you call it when the job is done:

```http
POST /reports   {"year":2026,"callbackUrl":"https://client.example/report-ready"}
→ 202 Accepted

(later, your server calls the client)
POST https://client.example/report-ready   {"id":1,"status":"done"}
→ 204 No Content
```

This is a [webhook](03-Choosing-an-API-Style.md#webhooks) tied to one request, and the same advice on signatures, duplicates, and fast answers applies. Browsers and mobile apps can't receive calls like this, so they need polling or a stream.

Two cautions:

- Your server is now calling an address that a caller chose, which opens the door to [SSRF](08-Securing-an-API.md#other-common-holes). Allow only registered addresses.
- Callbacks can be lost. Keep the status URL as well, so that a client that missed the call can still find out.

## Streaming a request

Uploads can stream too. A server that reads a 2 GB file into memory before handling it will fall over after a few simultaneous users. Reading the body as a stream and writing it straight to storage keeps memory use small and steady.

Three common approaches:

| Approach | How it works | Trade-off |
| --- | --- | --- |
| **Stream through your API** | Copy the request body to storage as it arrives | Simple, but all the traffic passes through your servers |
| **Direct upload** | Your API returns a short-lived signed URL, and the client uploads straight to storage such as Azure Blob Storage or Amazon S3 | Takes the load off your API, with one more step for the client |
| **Chunked upload** | The client sends numbered parts and can resend a failed one | Survives bad connections, but both sides need more code |

Set a size limit in every case.

## Choosing a pattern

| Situation | Pattern |
| --- | --- |
| Create a book | Request and response |
| AI answer shown as it is written | `POST` with a streamed response |
| Export a million rows | Streamed JSON Lines, or a job if preparing it takes minutes |
| Convert a video | Accept, then poll. Add a callback for server clients |
| Show progress of that conversion | A job, plus an SSE stream of its progress |
| Live scoreboard | SSE |
| Shared document editing | WebSocket |

Start with plain request and response. Each step beyond it adds states to handle: half-finished streams, lost jobs, repeated callbacks. Take that on when waiting has become a real problem.
