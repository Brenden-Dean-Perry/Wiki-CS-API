# Build your first API

[← Web APIs](../README.md) | [Previous: How web APIs work](01-How-Web-APIs-Work.md) | [Next: Choosing an API style →](03-Choosing-an-API-Style.md)

You will build a small API that lists books, returns one, and adds one. It takes about 30 lines of C#. A Python version follows. Pick either language, since the ideas are the same.

## Before you start

- For C#: install the [.NET SDK](https://dotnet.microsoft.com/download), then check it with `dotnet --version`.
- For Python: install [Python](https://www.python.org/downloads/), then check it with `python --version`.

You need two terminals: one runs the API, and the other calls it. The commands use `curl`, a tool for sending HTTP requests. In Windows PowerShell, type `curl.exe`, because plain `curl` can mean a different command there.

## Step 1: Create and run a project

```bash
dotnet new web -o BookApi
cd BookApi
dotnet run --urls http://localhost:5080
```

`localhost` means your own computer, and `5080` is the **port**, a number that tells programs on one machine apart. In the second terminal:

```bash
curl http://localhost:5080/
# Hello World!
```

You have a running web API. It has one endpoint: `GET /`.

## Step 2: Return some books

Stop the server with Ctrl+C and replace everything in `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var books = new List<Book>
{
    new(1, "Clean Code"),
    new(2, "Refactoring")
};

// Read all books
app.MapGet("/books", () => books);

// Read one book
app.MapGet("/books/{id}", (int id) =>
{
    var book = books.FirstOrDefault(b => b.Id == id);
    return book is null ? Results.NotFound() : Results.Ok(book);
});

// Add a book
app.MapPost("/books", (Book book) =>
{
    books.Add(book);
    return Results.Created($"/books/{book.Id}", book);
});

app.Run();

record Book(int Id, string Title);
```

- **`MapGet("/books", ...)`** says: when a `GET` request arrives for `/books`, run this function.
- **`{id}`** is a placeholder. For `/books/2`, the framework converts `2` to an integer and passes it in as `id`.
- **`Book book`** in the `POST` handler is filled in from the JSON body.
- **Returning an object** turns it into JSON automatically.
- **`Results.NotFound()`** and the others choose the status code.

## Step 3: Call it

Start it again with the same `dotnet run` command. Then:

```bash
curl http://localhost:5080/books
# [{"id":1,"title":"Clean Code"},{"id":2,"title":"Refactoring"}]
```

Ask for a book that doesn't exist. The `-i` option also shows the status code and headers:

```bash
curl -i http://localhost:5080/books/99
# HTTP/1.1 404 Not Found
```

Add one. `-H` sets a header, and `-d` sets the body, which also makes it a `POST`:

```bash
curl -i -H "Content-Type: application/json" -d '{"id":3,"title":"The Pragmatic Programmer"}' http://localhost:5080/books
# HTTP/1.1 201 Created
# Location: /books/3
# {"id":3,"title":"The Pragmatic Programmer"}
```

In the Windows Command Prompt and older versions of PowerShell, the quotes need different treatment. There it is easier to send this request from a tool such as Postman or Bruno.

## Step 4: Call it from a program

Curl is for trying things out. Real clients are programs. In another folder, run `dotnet new console -o BookClient` and put this in its `Program.cs`:

```csharp
using System.Net.Http.Json;

using var client = new HttpClient { BaseAddress = new Uri("http://localhost:5080") };

var book = await client.GetFromJsonAsync<Book>("/books/1");
Console.WriteLine(book?.Title);
// Clean Code

record Book(int Id, string Title);
```

The two programs share no code. They agree only on the URL and the JSON, which is why the client could just as well be written in Python or JavaScript.

`GetFromJsonAsync` throws an `HttpRequestException` for a status code outside `2xx`. In a long-running application, reuse one `HttpClient` or get one from `IHttpClientFactory`. Creating and disposing one per request can use up the machine's available network ports.

## The same API in Python

```bash
pip install "fastapi[standard]"
```

`main.py`:

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()


class Book(BaseModel):
    id: int
    title: str


books = [Book(id=1, title="Clean Code"), Book(id=2, title="Refactoring")]


@app.get("/books")
def get_all():
    return books


@app.get("/books/{book_id}")
def get_one(book_id: int):
    for book in books:
        if book.id == book_id:
            return book
    raise HTTPException(status_code=404)


@app.post("/books", status_code=201)
def add(book: Book):
    books.append(book)
    return book
```

Run `fastapi dev main.py`, then open `http://127.0.0.1:8000/docs` in a browser. FastAPI builds a page where you can try each endpoint without `curl`.

## What this version leaves out

| Missing | What goes wrong | Covered in |
| --- | --- | --- |
| Storage | Books disappear when the server stops | Your choice of database |
| Validation | An empty title is accepted | [.NET](06-APIs-in-DotNet.md), [Python](07-APIs-in-Python.md) |
| Server-chosen ids | Two clients can both add book 3 | [.NET](06-APIs-in-DotNet.md), [Python](07-APIs-in-Python.md) |
| Safety under load | Requests run at the same time, and `List` isn't built for that | [.NET](06-APIs-in-DotNet.md#the-shared-code) |
| Security | Anyone can add books | [Securing an API](08-Securing-an-API.md) |
