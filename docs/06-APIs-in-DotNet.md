# APIs in .NET

[← Web APIs](../README.md) | [Previous: How responses arrive](05-How-Responses-Arrive.md) | [Next: APIs in Python →](07-APIs-in-Python.md)

**ASP.NET Core** is .NET's web framework. It gives you two ways to write an HTTP API:

- **Minimal APIs** map a route straight to a function.
- **Controllers** group related endpoints as methods on a class.

**Microsoft recommends minimal APIs for new projects.** Controllers are still fully supported, and are a sound choice when you need one of their extra features or already have a controller codebase. You can also use both in one app.

This page builds the same small book API both ways. It extends the one from [Build your first API](02-Build-Your-First-API.md) with prices, validation, and ids chosen by the server.

To follow along, create a project with `dotnet new web -o BookApi`, add the files below, and start it with `dotnet run --urls http://localhost:5080`. Use a separate project for each version.

## The shared code

Both versions use this file. `Book` is the response, `CreateBookRequest` is the input, and `BookStore` stands in for a database. The input has no `Id`, because the server chooses it.

`Books.cs`:

```csharp
using System.Collections.Concurrent;
using System.ComponentModel.DataAnnotations;

public record Book(int Id, string Title, decimal Price);

public record CreateBookRequest(
    [Required, StringLength(200)] string Title,
    [Range(0.01, 1000)] decimal Price);

public class BookStore
{
    private readonly ConcurrentDictionary<int, Book> _books = new()
    {
        [1] = new Book(1, "Clean Code", 39.99m),
        [2] = new Book(2, "Refactoring", 47.50m)
    };
    private int _lastId = 2;

    public IEnumerable<Book> All() => _books.Values.OrderBy(b => b.Id);

    public Book? Find(int id) => _books.GetValueOrDefault(id);

    public Book Add(CreateBookRequest request)
    {
        var book = new Book(Interlocked.Increment(ref _lastId), request.Title, request.Price);
        _books[book.Id] = book;
        return book;
    }
}
```

Requests run at the same time on different threads, so the store uses `ConcurrentDictionary` and `Interlocked`. A plain `Dictionary` could be corrupted here.

## Version 1: minimal API

`Program.cs`:

```csharp
using Microsoft.AspNetCore.Http.HttpResults;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<BookStore>();
builder.Services.AddValidation();
builder.Services.AddProblemDetails();

var app = builder.Build();

var books = app.MapGroup("/books");

books.MapGet("/", (BookStore store) => store.All());

books.MapGet("/{id:int}", Results<Ok<Book>, NotFound> (int id, BookStore store) =>
    store.Find(id) is { } book ? TypedResults.Ok(book) : TypedResults.NotFound());

books.MapPost("/", (CreateBookRequest request, BookStore store) =>
{
    var book = store.Add(request);
    return TypedResults.Created($"/books/{book.Id}", book);
});

app.Run();
```

Piece by piece:

- **`AddSingleton<BookStore>()`** registers the store with **dependency injection** (DI). The framework creates it and passes it to any handler that asks for one.
- **`AddValidation()`** turns on checking of attributes such as `[Required]`. Without this line, minimal APIs ignore them.
- **`AddProblemDetails()`** makes the framework's errors use the [Problem Details](04-Designing-a-REST-API.md#return-errors-in-one-format) format.
- **`MapGroup("/books")`** gives several endpoints a shared prefix. Settings such as authorization can also be applied to the whole group.
- **Parameters are filled in automatically**, which is called **binding**. `id` comes from the route, `store` from DI, and `request` from the JSON body.
- **`{id:int}`** matches only integers, so `/books/abc` gets a `404` without running your code.
- **`store.Find(id) is { } book`** means "if the result isn't null, call it `book`".
- **`Results<Ok<Book>, NotFound>`** is the handler's return type, and lists every possible outcome. The compiler rejects any other, and documentation tools can read it. That is the reason to use `TypedResults` here instead of the simpler `Results` from the first API.

## Version 2: controller

`BooksController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("books")]
public class BooksController(BookStore store) : ControllerBase
{
    [HttpGet]
    public IEnumerable<Book> GetAll() => store.All();

    [HttpGet("{id:int}")]
    public ActionResult<Book> GetById(int id) =>
        store.Find(id) is { } book ? book : NotFound();

    [HttpPost]
    public ActionResult<Book> Create(CreateBookRequest request)
    {
        var book = store.Add(request);
        return CreatedAtAction(nameof(GetById), new { id = book.Id }, book);
    }
}
```

`Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<BookStore>();
builder.Services.AddControllers();

var app = builder.Build();
app.MapControllers();
app.Run();
```

- **`[ApiController]`** turns on API behavior, including an automatic `400` when validation fails.
- **`[HttpGet("{id:int}")]`** is added to the class's `[Route("books")]`, giving `/books/{id}`.
- **`ActionResult<Book>`** means the method returns either a `Book` or a status such as `NotFound()`.
- **`BooksController(BookStore store)`** receives its dependencies through the constructor, so all its methods share them.
- **`CreatedAtAction`** builds the `Location` URL from the `GetById` route, so it stays correct if the route changes.

## Both behave the same way

Same status codes, same data:

```http
GET /books/1
→ 200 OK
  {"id":1,"title":"Clean Code","price":39.99}

GET /books/99
→ 404 Not Found

POST /books   {"title":"Domain-Driven Design","price":54.99}
→ 201 Created
  {"id":3,"title":"Domain-Driven Design","price":54.99}

POST /books   {"title":"","price":-5}
→ 400 Bad Request
  Problem Details listing errors for Title and Price
```

There are two small differences. For the `404`, the controller version adds a Problem Details body, while the minimal version sends an empty one. Adding `app.UseStatusCodePages();` to the minimal version fills it in. And `CreatedAtAction` sends a full URL in `Location`, where the minimal version sends `/books/3`.

## How a request travels

Both styles share the server (**Kestrel**), the middleware, and routing. **Middleware** is a chain of components that every request passes through, such as logging and authentication. The styles differ only at the end. **Filters** are like middleware for particular endpoints: code that runs just before and after a handler.

```mermaid
flowchart LR
    R[Request] --> K[Kestrel]
    K --> M[Middleware<br/>and routing]
    M --> F[Parameter binding and<br/>endpoint filters]
    F --> H[Handler function]
    M --> MF[MVC filters and<br/>model binding]
    MF --> A[Controller method]
```

The controller path goes through **MVC**, an older and larger part of the framework with more extension points. That accounts for both the additional features and the additional overhead per request.

## Minimal APIs or controllers?

| | Minimal APIs | Controllers |
| --- | --- | --- |
| Setup code | Very little | A class and attributes |
| Structure | You choose it | Built in: one class per resource |
| Dependencies | Each handler lists its own | Shared through the constructor |
| Validation | Built in, after `AddValidation()` | Built in, with `[ApiController]` |
| Cross-cutting code | Endpoint filters | Several filter types (action, result, exception, and others) |
| Custom model binders | No. Simpler hooks such as `BindAsync` | Yes, with `IModelBinder` |
| OData | Use controllers instead | Yes |
| Native AOT | Partly supported | Not supported |
| Overhead per request | Lower | Slightly higher |

Three terms from the table:

- **Model binder**: code that turns request data into a parameter. You write your own for unusual formats.
- **OData**: a standard for rich queries in the URL.
- **Native AOT**: compiling the app to machine code ahead of time, for faster startup and lower memory use.

### Pros and cons

**Minimal APIs**

- Pros: little ceremony, easy to read from top to bottom, faster startup, and each handler shows exactly what it needs.
- Cons: nothing stops `Program.cs` from growing to 2,000 lines, so the team has to agree on a structure.

**Controllers**

- Pros: a familiar layout that most .NET developers know, mature extension points, and natural grouping.
- Cons: more boilerplate, and a constructor can collect many dependencies that each method uses only in part.

### Which should you pick?

| Situation | Choice |
| --- | --- |
| New API or microservice | Minimal APIs |
| Existing controller app | Stay with controllers. A rewrite rarely pays for itself |
| You need OData, custom model binders, or the MVC application model | Controllers |
| You need Native AOT | Minimal APIs |
| A large team that wants a fixed structure | Either. Controllers provide one, and minimal APIs need a convention |

Don't choose on speed alone. In most APIs, one database query takes far longer than the difference between the two.

## Keeping minimal APIs organized

Move each feature's endpoints into an extension method:

```csharp
public static class BookEndpoints
{
    public static void MapBooks(this IEndpointRouteBuilder app)
    {
        var books = app.MapGroup("/books");
        books.MapGet("/", GetAll);
    }

    private static IEnumerable<Book> GetAll(BookStore store) => store.All();
}
```

`Program.cs` then needs one line per feature: `app.MapBooks();`. Handlers become named methods that a test can call directly.

## Other .NET options

| Option | What it is | Consider it when |
| --- | --- | --- |
| **FastEndpoints** | A third-party library with one class per endpoint | You want more structure than minimal APIs give |
| **gRPC for .NET** | gRPC services inside ASP.NET Core | Your services call each other heavily |
| **Hot Chocolate** | A GraphQL server | Clients need flexible queries |
| **SignalR** | Real-time messaging over WebSockets, with fallbacks | You need chat or live updates |
| **Azure Functions** | Code that runs on demand without a server to manage | Traffic is occasional or driven by events |
