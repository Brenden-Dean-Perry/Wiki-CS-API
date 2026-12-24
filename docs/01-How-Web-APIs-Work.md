# How web APIs work

[← Web APIs](../README.md) | [Next: Build your first API →](02-Build-Your-First-API.md)

Most web APIs are built on HTTP. This page covers the parts of HTTP that every API developer uses. You don't need to memorize the tables. Read them once, and come back when you need them.

## The life of a request

```mermaid
sequenceDiagram
    participant C as Client
    participant S as API server
    participant D as Database
    C->>S: POST /books with JSON body
    S->>S: Match the path to a handler
    S->>S: Check identity and validate input
    S->>D: Save the book
    D-->>S: New id 3
    S-->>C: 201 Created with the new book
```

1. The client opens a connection and sends a request.
2. The server uses **routing** to match the method and path to a piece of code, called a **handler**. A method and path together are an **endpoint**, such as `POST /books`.
3. The server checks who is calling and whether the input is valid.
4. The handler does the work.
5. The result is turned into text or bytes, called **serialization**, and sent back.

HTTP is **stateless**: the server doesn't have to remember earlier requests, so each one carries everything needed to understand it, including proof of who is calling. This is why any of ten identical servers can answer your next request, and it makes APIs easier to scale. Stateless describes the conversation only. The server still stores data in its database.

## Methods

The method states the intent.

| Method | Purpose | Safe | Idempotent |
| --- | --- | --- | --- |
| `GET` | Read | Yes | Yes |
| `POST` | Create something, or run an action | No | No |
| `PUT` | Replace something completely | No | Yes |
| `PATCH` | Change part of something | No | Not guaranteed |
| `DELETE` | Remove something | No | Yes |

**Safe** means the request asks for no change on the server. **Idempotent** means that sending the same request several times is intended to leave the server in the same state as sending it once.

An elevator button is idempotent: pressing it five times still brings one elevator. A vending machine button is not.

This matters when networks fail. If a `DELETE /books/3` times out, the client can send it again, because the book ends up gone either way. If a `POST /orders` times out, sending it again might place a second order. [Designing a REST API](04-Designing-a-REST-API.md#safe-retries-for-post) shows how to fix that.

Idempotent describes the state on the server, so the response may differ. The first `DELETE` might return `204`, and the second `404`.

These are promises your code has to keep. Nothing stops you from writing a `GET` that deletes data, but browsers, caches, and crawlers assume `GET` is safe and may send one at any time.

## Status codes

The first digit gives the category.

| Range | Meaning | Whose problem? |
| --- | --- | --- |
| `2xx` | It worked | Nobody's |
| `3xx` | Look elsewhere, or use your cached copy | Nobody's |
| `4xx` | The request was wrong | The client's |
| `5xx` | The server failed | The server's |

The ones you will use most:

| Code | Use it when |
| --- | --- |
| `200 OK` | The request worked and there is a body |
| `201 Created` | Something was created. Add a `Location` header with its URL |
| `202 Accepted` | The work was accepted but isn't finished |
| `204 No Content` | It worked and there is nothing to return |
| `400 Bad Request` | The request is malformed or invalid |
| `401 Unauthorized` | The caller isn't identified. Despite the name, it is about authentication |
| `403 Forbidden` | The caller is identified but not allowed |
| `404 Not Found` | There is nothing at this URL |
| `409 Conflict` | The request clashes with the current state, such as a duplicate |
| `422 Unprocessable Content` | The body can be read, but its values break a rule |
| `429 Too Many Requests` | The caller has hit a rate limit |
| `500 Internal Server Error` | An unexpected failure, usually an unhandled exception |
| `503 Service Unavailable` | The server is overloaded or down for now |

`400` and `422` overlap, and frameworks differ. For a negative price, ASP.NET Core returns `400` by default and FastAPI returns `422`. Either is fine. Pick one and use it throughout your API.

Accurate codes matter because software acts on them. A client may retry a `503` but should not retry a `400`, since the same bad request will fail again.

## Where data goes in a request

| Place | Example | Use it for |
| --- | --- | --- |
| Path | `/books/42` | Identifying one thing |
| Query string | `/books?author=Martin&limit=20` | Filtering, sorting, and paging |
| Header | `Authorization: Bearer eyJ...` | Information about the request |
| Body | `{ "title": "Refactoring" }` | The data itself |

Keep passwords and tokens out of the URL. URLs are often written to logs and browser history.

## JSON

Most web APIs send **JSON** (JavaScript Object Notation):

```json
{
  "id": 42,
  "title": "Refactoring",
  "price": 47.50,
  "addedAt": "2026-03-14T09:30:00Z",
  "tags": ["design", "code"],
  "subtitle": null
}
```

Two traps to know about:

- **JSON has no date type.** Send a moment in time as an ISO 8601 string with a time zone, as in `addedAt` above. The `Z` means UTC. For a plain calendar date, such as a birthday, send `"2026-03-14"` with no time.
- **Large integers can lose precision.** JavaScript reads every JSON number as a double, which represents integers exactly only up to 9,007,199,254,740,991. Send larger ids as strings.

## Calling an API from code

This JavaScript runs in a browser. `"/books/1"` has no host, so the request goes to the site the page came from:

```javascript
const response = await fetch("/books/1");
if (!response.ok) {
  throw new Error(`Request failed: ${response.status}`);
}
const book = await response.json();
console.log(book.title); // Clean Code
```

`fetch` throws an error only when no usable response arrives, for example because the network is down. A `404` or `500` still counts as a response, so check `response.ok` yourself.

The [next page](02-Build-Your-First-API.md#step-4-call-it-from-a-program) does the same in C#, against an API you have built.

## How APIs are used

| Kind | Who calls it | Example |
| --- | --- | --- |
| **Private** (internal) | Your own apps and services | A mobile app's backend |
| **Partner** | Chosen businesses | A supplier updating stock levels |
| **Public** | Anyone who signs up | Payments, maps, and weather services |

The wider the audience, the harder it is to change the contract, because you can't ask every caller to update at once.
