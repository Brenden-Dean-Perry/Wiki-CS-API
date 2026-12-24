# APIs in Python

[← Web APIs](../README.md) | [Previous: APIs in .NET](06-APIs-in-DotNet.md) | [Next: Securing an API →](08-Securing-an-API.md)

**FastAPI** is a popular Python framework built specifically for APIs. Its central idea is that you write ordinary Python **type hints**, such as `price: float`, and it uses them to convert input, validate it, and document it.

It builds on two libraries: **Starlette** handles HTTP, and **Pydantic** handles data validation.

## The book API in FastAPI

This extends the one from [Build your first API](02-Build-Your-First-API.md#the-same-api-in-python) with prices, validation, and ids chosen by the server.

Install FastAPI in a **virtual environment**, a private set of packages for one project:

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install "fastapi[standard]"
```

`main.py`:

```python
from itertools import count

from fastapi import FastAPI, HTTPException, Response
from pydantic import BaseModel, Field

app = FastAPI(title="Books")


class CreateBookRequest(BaseModel):
    title: str = Field(min_length=1, max_length=200)
    price: float = Field(gt=0, le=1000)


class Book(BaseModel):
    id: int
    title: str
    price: float


books = {
    1: Book(id=1, title="Clean Code", price=39.99),
    2: Book(id=2, title="Refactoring", price=47.50),
}
next_id = count(3)


@app.get("/books")
def get_all() -> list[Book]:
    return list(books.values())


@app.get("/books/{book_id}")
def get_by_id(book_id: int) -> Book:
    if book_id not in books:
        raise HTTPException(status_code=404, detail="Book not found")
    return books[book_id]


@app.post("/books", status_code=201)
def create(request: CreateBookRequest, response: Response) -> Book:
    book = Book(id=next(next_id), title=request.title, price=request.price)
    books[book.id] = book
    response.headers["Location"] = f"/books/{book.id}"
    return book
```

Run it with `fastapi dev main.py`, then open `http://127.0.0.1:8000/docs`. FastAPI has built an interactive page where you can try every endpoint.

A `@app.get(...)` line is a **decorator**. It registers the function below it as the handler for that endpoint. `Field(...)` adds rules: `gt` means greater than, and `le` means less than or equal to.

What the hints do:

- **`book_id: int`** converts the path text to an integer. `/books/abc` gets a `422` before your function runs.
- **`request: CreateBookRequest`** is a Pydantic model, so it is read from the JSON body and checked.
- **`-> Book`** sets the response shape. Fields that aren't on `Book` are removed, which helps prevent leaks.

`float` keeps the example short, but it can't represent every decimal amount exactly. For real money, use `Decimal` or whole cents. Pydantic writes a `Decimal` to JSON as a string, such as `"39.99"`, so tell your clients to expect that.

Python itself doesn't enforce type hints when the program runs. FastAPI and Pydantic read them and do the checking, so it happens at the edges of your API and not inside your own functions.

An invalid request, `{"title": "", "price": -5}`, returns `422` with a list of errors:

```json
{
  "detail": [
    {
      "type": "string_too_short",
      "loc": ["body", "title"],
      "msg": "String should have at least 1 character",
      "input": "",
      "ctx": { "min_length": 1 }
    }
  ]
}
```

The real response has a second entry for `price`. This is FastAPI's own format, so if you want Problem Details, add an exception handler.

## `def` or `async def`?

This is the most important FastAPI concept to get right, because a mistake here can freeze the whole server. **If you are unsure, write plain `def`.** It is the safe choice, and the rest of this section explains why.

FastAPI runs on an **event loop**: one thread that switches between many requests. When a request waits for something, `await` hands the thread to another request.

Picture one waiter serving many tables. While the kitchen cooks for table 1, the waiter serves table 2. If the waiter stands in the kitchen until the food is ready, every table waits.

```mermaid
flowchart TD
    R[Request] --> Q{How is the<br/>handler written?}
    Q -->|async def| L[Runs on the event loop]
    Q -->|def| T[Runs in a thread pool]
    L --> W{Does it block?}
    W -->|No, it uses await| OK[Other requests continue]
    W -->|Yes| BAD[Every request on this<br/>process waits]
    T --> OK2[The event loop stays free]
```

| Your handler | Write |
| --- | --- |
| Uses async libraries (`await client.get(...)`) | `async def` |
| Uses blocking libraries (`requests`, many database drivers) | `def` |
| Isn't something you're sure about | `def` |

The mistake to avoid:

```python
import asyncio
import time

from fastapi import FastAPI

app = FastAPI()


@app.get("/wrong")
async def wrong():
    time.sleep(1)  # blocks the event loop, so every other request waits
    return "done"


@app.get("/right")
async def right():
    await asyncio.sleep(1)  # hands the thread back while waiting
    return "done"


@app.get("/also-right")
def also_right():
    time.sleep(1)  # blocks only one thread from the pool
    return "done"
```

Five requests at the same time to each endpoint took:

```text
/wrong       5.0 s
/right       1.0 s
/also-right  1.0 s
```

A **thread pool** is a fixed set of worker threads, 40 by default here. The 41st blocking request has to wait for a free one, which is why async libraries scale better when you have many slow calls.

Async helps with **waiting**, such as database and network calls. It doesn't speed up **computing**. For heavy calculation, use more processes or a background worker.

## Dependency injection

`Depends` runs a function first and passes in its result. It suits anything several endpoints share, such as a database session or a check on the caller:

```python
from typing import Annotated

from fastapi import Depends, FastAPI

app = FastAPI()


def paging(offset: int = 0, limit: int = 20) -> dict:
    return {"offset": offset, "limit": min(limit, 100)}


@app.get("/books")
def list_books(page: Annotated[dict, Depends(paging)]):
    return page

# GET /books?limit=500  →  {"offset":0,"limit":100}
```

In .NET you register services centrally in `Program.cs`. In FastAPI each endpoint names the function it depends on.

## Streaming

To send results as they are produced, use `yield` in place of `return`. [How responses arrive](05-How-Responses-Arrive.md#streaming-a-response) explains when this is worth doing.

```python
import asyncio
from collections.abc import AsyncIterable

from fastapi import FastAPI
from fastapi.sse import EventSourceResponse
from pydantic import BaseModel

app = FastAPI()


class Question(BaseModel):
    text: str


class Word(BaseModel):
    word: str


async def answer(question: Question) -> AsyncIterable[Word]:
    for word in f"You asked: {question.text}".split():
        await asyncio.sleep(0.2)
        yield Word(word=word)


# JSON Lines: one JSON object per line
@app.post("/answers/lines")
async def answer_lines(question: Question) -> AsyncIterable[Word]:
    async for word in answer(question):
        yield word


# Server-Sent Events: for browsers
@app.post("/answers/events", response_class=EventSourceResponse)
async def answer_events(question: Question) -> AsyncIterable[Word]:
    async for word in answer(question):
        yield word
```

```text
/answers/lines               /answers/events
{"word":"You"}               data: {"word":"You"}
{"word":"asked:"}
{"word":"Hi"}                data: {"word":"asked:"}

                             data: {"word":"Hi"}
```

For files and other raw bytes, return a `StreamingResponse` or `FileResponse`.

FastAPI also has `BackgroundTasks`, which runs a function after the response is sent. It suits short jobs such as sending an email. The work is lost if the server restarts, so use a proper queue, such as Celery, for anything important.

## Testing

`TestClient` calls the app without starting a server. Install `pytest`, save this as `test_main.py`, and run `pytest`:

```python
from fastapi.testclient import TestClient

from main import app

client = TestClient(app)


def test_missing_book_returns_404():
    response = client.get("/books/99")
    assert response.status_code == 404


def test_negative_price_is_rejected():
    response = client.post("/books", json={"title": "Test", "price": -5})
    assert response.status_code == 422
```

## Pros and cons

| Pros | Cons |
| --- | --- |
| Very little code for validation and documentation | Blocking code inside `async def` stalls the server |
| Interactive documentation by default | No built-in database layer or admin site. You choose the parts |
| Strong async support | Fewer conventions, so large projects need their own structure |
| Direct access to Python's data and machine learning libraries | Raw throughput is usually below .NET, Go, or Java |

## Alternatives in Python

| Framework | Style | Choose it when |
| --- | --- | --- |
| **FastAPI** | Type hints, async, APIs first | A new API, or serving a machine learning model |
| **Flask** | Small and flexible | A small app, or an existing Flask codebase |
| **Django REST Framework** | Built on Django, with its database layer, admin site, and login system | A database-heavy app that needs those parts |
| **Django Ninja** | FastAPI-like type hints on Django | You use Django but like FastAPI's style |
| **Litestar** | Similar to FastAPI, with more built in | You want async and typing with more structure |

Here is the same endpoint in Flask, for contrast:

```python
from flask import Flask, jsonify, request

app = Flask(__name__)


@app.post("/books")
def create():
    data = request.get_json()
    if not data.get("title"):
        return jsonify(error="title is required"), 400
    return jsonify(id=3, title=data["title"]), 201
```

Validation is your job here, and there is no generated documentation unless you add an extension.

## FastAPI or ASP.NET Core?

| | FastAPI | ASP.NET Core |
| --- | --- | --- |
| Type checking | When the program runs, at the API's edges | When it compiles, plus validation at the edges |
| Default validation error | `422` | `400` |
| Documentation UI | Included | Add a UI package |
| CPU-heavy work | Usually needs several processes | Uses many threads in one process |
| Built-in parts | Few | Many: DI, configuration, authentication, rate limiting |
| Best fit | Machine learning, data work, small services | Large systems, high throughput, .NET teams |

FastAPI and minimal APIs look much alike: both map a route to a function and fill in its parameters. **Your team's main language and the libraries you need are better reasons to choose than benchmark results.** It is also common to use both, with a .NET API as the main backend calling a small FastAPI service that runs a model.

If you work in another language, the equivalents are Express, Fastify, or NestJS for Node.js, Spring Boot for Java, and the standard `net/http` package or Gin for Go. The design ideas in this guide apply to all of them.
