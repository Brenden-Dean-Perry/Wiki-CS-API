# Choosing an API style

[← Web APIs](../README.md) | [Previous: Build your first API](02-Build-Your-First-API.md) | [Next: Designing a REST API →](04-Designing-a-REST-API.md)

An API style is a set of conventions for how clients and servers talk. The API you built on the last page follows the most common one, REST.

**If this is your first project, use REST.** You can read that section, skim the rest, and come back when REST gets in your way.

## The styles in plain words

| Style | In plain words | Typical use |
| --- | --- | --- |
| [REST](#rest) | Every thing has a URL, and you read or change it | Public APIs and most web apps |
| [GraphQL](#graphql) | You send a list of exactly the fields you want | Apps with many different screens |
| [gRPC](#grpc) | You call a function that happens to run on another machine | Traffic between your own services |
| [Server-Sent Events](#server-sent-events) | The server keeps talking, and you listen | Live feeds, progress, AI text output |
| [WebSocket](#websocket) | Both sides can talk at any time | Chat, games, shared editing |
| [Webhook](#webhooks) | "Don't call us, we'll call you" | Telling another system something happened |
| [SOAP](#soap) | Formal XML messages under a strict contract | Existing enterprise systems |

Once you know what each one does, the [decision chart](#which-style-should-you-choose) helps you pick.

## REST

**REST** (Representational State Transfer) models a system as **resources**, which are things with URLs. You act on them with the standard HTTP methods.

```http
GET    /books/1        read a book
PUT    /books/1        replace it
DELETE /books/1        remove it
GET    /books/1/reviews    read its reviews
```

Strictly, REST is a set of architectural constraints. One of them is that responses contain links telling the client what it can do next, known as **HATEOAS** (hypermedia as the engine of application state). Most APIs called "REST" skip that one, so "HTTP API" is the more exact name. This guide uses REST in its everyday sense.

| Pros | Cons |
| --- | --- |
| Works from any language, and easy to test with `curl` | **Over-fetching**: getting fields you don't need |
| `GET` responses can use standard HTTP caching | **Under-fetching**: needing several calls to build one screen |
| Familiar to almost every developer | Conventions vary between APIs |

## GraphQL

With **GraphQL**, there is usually one endpoint, and the client sends a query describing exactly the data it wants. The server publishes a typed **schema** of what can be asked for.

```graphql
query {
  book(id: 1) {
    title
    reviews(first: 2) { rating }
  }
}
```

```json
{
  "data": {
    "book": { "title": "Clean Code", "reviews": [{ "rating": 5 }, { "rating": 4 }] }
  }
}
```

One request replaced two REST calls, and no unused fields came back.

| Pros | Cons |
| --- | --- |
| Clients choose their fields, so new screens need fewer server changes | Queries usually go by `POST`, so ordinary HTTP caching doesn't apply |
| One request can cover related data | A client can write a very expensive query, so you need depth or cost limits |
| The schema is typed and can be explored with tools | Errors often arrive with status `200`, in an `errors` field |

It also makes the **N+1 problem** easy to hit. Asking for 50 books and each one's author can run 1 query for the books plus 50 for the authors. The usual cure is **batching**: collect the 50 author ids, then load them in one query. GraphQL libraries often call the tool for this a DataLoader.

## gRPC

**gRPC** makes a network call look like calling a function, a model known as **RPC** (remote procedure call). You define the contract in a `.proto` file, and tools generate the client and server code.

```protobuf
syntax = "proto3";

service BookService {
  rpc GetBook (GetBookRequest) returns (Book);
  rpc WatchPrices (WatchRequest) returns (stream PriceChange);
}

message GetBookRequest { int32 id = 1; }
message WatchRequest { int32 book_id = 1; }
message PriceChange { int32 book_id = 1; int64 price_cents = 2; }
message Book { int32 id = 1; string title = 2; int64 price_cents = 3; }
```

The numbers are field tags. The binary format, **Protocol Buffers**, sends the tag in place of the field name, which is one reason its messages are small. It also means you must never reuse a tag for a different field.

| Pros | Cons |
| --- | --- |
| Small messages and fast parsing | Browsers can't call it directly. They need an adapter, such as gRPC-Web |
| Generated, strongly typed clients in many languages | Binary messages are hard to read while debugging |
| Streaming in both directions over HTTP/2 | Both sides need the `.proto` file and its tooling |

Because the call looks local, it is easy to forget that it isn't. It can still be slow or fail, so set a deadline on every call.

## Real-time styles

Without a push channel, a client has to **poll**: ask again and again whether anything changed. Polling every 30 seconds is simple and often good enough. When it isn't, the server can push. This section introduces the technologies. [How responses arrive](05-How-Responses-Arrive.md) shows how to build with them, and what can go wrong.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: Polling
    C->>S: Anything new?
    S-->>C: No
    C->>S: Anything new?
    S-->>C: Yes, here it is
    Note over C,S: Server-Sent Events
    C->>S: Open a stream
    S-->>C: Event 1
    S-->>C: Event 2
    Note over C,S: WebSocket
    C->>S: Upgrade the connection
    S-->>C: Message
    C->>S: Message
```

### Server-Sent Events

**Server-Sent Events** (SSE) is an ordinary HTTP response that stays open while the server adds text to it. Browsers support it through `EventSource`, which reconnects automatically. It is the simplest choice when data flows only from server to client, such as progress updates or AI text appearing word by word.

What travels over the wire is plain text, with a blank line after each event:

```text
data: {"progress": 40}

data: {"progress": 80}
```

```javascript
const events = new EventSource("/reports/88/progress");
events.onmessage = e => console.log(JSON.parse(e.data).progress);
// 40
// 80
```

### WebSocket

A **WebSocket** starts as an HTTP request, then switches to a two-way connection where either side can send at any time. Use it when the client also sends often, as in chat or games.

```javascript
const socket = new WebSocket("wss://chat.example.com/room/1");
socket.onopen = () => socket.send("Hello");
socket.onmessage = e => console.log(e.data);
```

`wss://` is the encrypted form, as `https://` is for HTTP.

The cost is that connections are long-lived and tied to one server. If Ana is connected to server 1 and Ben to server 2, the servers need a shared channel, such as Redis (a fast in-memory data store), to pass messages between them. In .NET, **SignalR** handles reconnection and scaling support for you.

### Webhooks

A **webhook** reverses the roles: you give another system a URL, and it sends a `POST` there when something happens. A payment provider might call `https://yourshop.example/webhooks/payments` when a payment succeeds:

```http
POST /webhooks/payments
X-Signature: 5d41402a...

{ "eventId": "evt_701", "type": "payment.succeeded", "orderId": 91 }
```

The header name and fields vary by provider.

When you receive webhooks:

- **Verify the signature.** Anyone can post to your URL, so providers usually sign the message with a shared secret.
- **Expect duplicates.** Providers retry when they get no answer. Store each event's id and skip ones you have seen.
- **Answer fast.** Save the event, return a `2xx`, and do the slow work afterwards.

## SOAP

**SOAP** sends XML messages described by a formal contract called a **WSDL**. It has standards for message signing, encryption, and more. You will meet it in banking, government, and older enterprise systems. Use it when the system you must connect to requires it.

## Which style should you choose?

```mermaid
flowchart TD
    A{Who starts the exchange?} -->|Client asks| B{Who calls it?}
    A -->|Server pushes| C{Who receives it?}
    B -->|Public or mixed clients| REST[REST]
    B -->|Many screens needing<br/>different data shapes| GQL[GraphQL]
    B -->|Your own services,<br/>high traffic| GRPC[gRPC]
    C -->|Another server| WH[Webhook]
    C -->|A browser, one way| SSE[Server-Sent Events]
    C -->|A browser, both ways| WS[WebSocket]
```

Two rules of thumb go with the chart:

- **Move away from REST when you can name the problem it isn't solving.** "Our mobile home screen makes nine calls" is a reason to look at GraphQL. "GraphQL is newer" isn't.
- **Styles can be mixed.** A common setup is REST for the public, gRPC between internal services, and webhooks for partners.

## Do you need an API at all?

A web API is one way to connect software. Sometimes another fits better.

| Alternative | How it works | Choose it when | Watch out for |
| --- | --- | --- | --- |
| **Method call or shared library** | The code runs in the same process | One app, or shared logic without shared data | Every user must update the library |
| **Message queue** | The sender leaves a message, and the receiver handles it later | Work can wait, or the receiver may be offline | Results arrive later, and duplicates are possible |
| **File transfer** | One side drops a file for the other | Large batches, such as a nightly export | Data is stale between files |
| **Shared database** | Both apps read the same tables | One team owns both apps | Any table change can break the other app |

The difference between an API and a queue is mostly about waiting. An API call is like a phone call: both sides must be available, and you get an answer now. A queue is like email: you send it and carry on.

Real systems mix these. A shop might take an order through REST, put a message on a queue for the warehouse, and use a webhook to tell a partner it shipped.
