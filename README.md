# Web APIs

A guide to what web APIs are, how to choose a style, and how to design and build a good one, with working examples in .NET and Python.

**New to APIs?** Read this page, then pages 1 and 2. By the end you will have built and called an API of your own. You should know the basics of one programming language. No web experience is needed.

## What is an API?

Think of ordering in a restaurant. You pick from a menu, the kitchen prepares the dish, and a plate comes back. You don't need to know how the kitchen works, and the kitchen can replace its oven without telling you. The menu is the agreement between you.

An **API** (application programming interface) is that menu for software. It is a defined set of operations that one program offers to others, together with the rules for calling them and what comes back.

The term is broad. The methods of a C# class library are an API, and so are the functions an operating system offers to programs. This guide covers **web APIs**: APIs that programs call over a network, usually with **HTTP**, the same protocol browsers use to load web pages.

```mermaid
flowchart LR
    Web[Web app] --> API
    Mobile[Mobile app] --> API
    Partner[Partner system] --> API
    subgraph Server[Your system]
        API[Web API] --> Logic[Business rules]
        Logic --> DB[(Database)]
    end
```

The program making the call is the **client**. The program answering is the **server**.

## What problem does it solve?

Suppose your program needs the price of a book from a shop's website.

**Without an API**, you download the web page and dig the price out of its HTML:

```html
<div class="product"><span class="price-lg">$39.99</span></div>
```

This is called scraping. It breaks as soon as someone renames `price-lg`, because the page was designed for people to look at, and nobody promised to keep its markup stable.

**With an API**, you ask for the data directly:

```http
GET /books/1
```

```json
{ "id": 1, "title": "Clean Code", "price": 39.99 }
```

The reply is **JSON**, a simple text format of names and values that every major language can read.

Now there is a **contract**: a documented promise about the request and the shape of the response. The shop can redesign its site or change its database, and your program keeps working.

## Why were web APIs created?

Programs have called each other across networks since well before the web. Early approaches often tied both sides to the same platform or needed heavy tooling. HTTP was already everywhere, passed through firewalls, and worked from any language, so developers began using it to exchange data as well as pages. In 2000, Roy Fielding described the design principles behind the web as **REST**, and simple HTTP APIs in that spirit became the common default.

## A first example

This request asks a server for one book:

```http
GET /books/1 HTTP/1.1
Host: api.example.com
Accept: application/json
```

| Part | Meaning |
| --- | --- |
| `GET` | The **method**: what you want to do. `GET` means read |
| `/books/1` | The **path**: which thing you mean |
| `Host` | Which server the request is for |
| `Accept` | A **header** (extra information about the request) asking for JSON |

The server replies:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{ "id": 1, "title": "Clean Code", "price": 39.99 }
```

`200 OK` is the **status code**, which says how it went. After the blank line comes the **body**, the data itself. Almost everything else in this guide builds on this exchange.

### Try it now

You can call a real API without writing code. Open this address in your browser. It belongs to JSONPlaceholder, a free service for practice:

<https://jsonplaceholder.typicode.com/todos/1>

```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```

Your browser sent a `GET` request, the same way your own programs will. The title is placeholder text.

## Pros and cons of web APIs

| Pros | Cons |
| --- | --- |
| One backend can serve web, mobile, and partner clients | A network call is far slower than a method call and can fail |
| Client and server can use different languages | Once others depend on the contract, changing it is hard |
| Each side can change internally without breaking the other | Every operation you offer has to be secured |
| Teams can work and deploy separately | Needs documentation, monitoring, and versioning |

If two pieces of code live in the same application, an ordinary method call is simpler and faster. [Choosing an API style](docs/03-Choosing-an-API-Style.md#do-you-need-an-api-at-all) covers when to skip the API.

## Where to go next

**Start here**, in order:

| Page | What it covers |
| --- | --- |
| [1. How web APIs work](docs/01-How-Web-APIs-Work.md) | Requests, methods, status codes, and JSON |
| [2. Build your first API](docs/02-Build-Your-First-API.md) | A working API in about 30 lines, in C# or Python |

**Then learn to make good choices:**

| Page | What it covers |
| --- | --- |
| [3. Choosing an API style](docs/03-Choosing-an-API-Style.md) | REST, GraphQL, gRPC, WebSockets, SSE, webhooks, SOAP, and non-API alternatives |
| [4. Designing a REST API](docs/04-Designing-a-REST-API.md) | URLs, errors, paging, safe retries, and versioning |
| [5. How responses arrive](docs/05-How-Responses-Arrive.md) | Request and response, streaming, background jobs, and callbacks |

**Go deeper in your language.** Read one, or both to compare:

| Page | What it covers |
| --- | --- |
| [6. APIs in .NET](docs/06-APIs-in-DotNet.md) | Minimal APIs and controllers side by side |
| [7. APIs in Python](docs/07-APIs-in-Python.md) | FastAPI, async, streaming, and how it compares with Flask, Django, and .NET |

**Before other people use your API:**

| Page | What it covers |
| --- | --- |
| [8. Securing an API](docs/08-Securing-an-API.md) | Authentication, authorization, tokens, CORS, and common holes |
| [9. Running an API in production](docs/09-Running-an-API-in-Production.md) | Documentation, tests, rate limits, timeouts, caching, and monitoring |

Met a word you don't know? Look in the [glossary](docs/10-Glossary.md).
