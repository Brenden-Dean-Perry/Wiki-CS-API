# Designing a REST API

[← Web APIs](../README.md) | [Previous: Choosing an API style](03-Choosing-an-API-Style.md) | [Next: How responses arrive →](05-How-Responses-Arrive.md)

Code can be rewritten in private. A published contract can't, so most of the design effort belongs here. The aim is an API where someone who has seen two endpoints can guess the third.

**For a first API, the sections up to and including paging are enough.** The later ones solve problems that appear once you have real users, several people editing the same data, or clients you don't control.

In the examples on this page and later ones, lines starting with `→` show the server's reply.

## Name things, and let methods be the verbs

| Avoid | Prefer |
| --- | --- |
| `GET /getBook?id=1` | `GET /books/1` |
| `POST /createBook` | `POST /books` |
| `POST /books/1/delete` | `DELETE /books/1` |
| `GET /authors/7/books/1/reviews/9` | `GET /reviews/9` |

- Use plural nouns for collections: `/books`, `/orders`.
- Nest one level when the child belongs to the parent: `/books/1/reviews`. Deeper paths are hard to use, and an id usually identifies the item by itself.
- Some actions don't map onto CRUD. `POST /orders/5/cancel` is clear, and better than forcing it into a `PATCH`.

## Keep the contract separate from the database

Returning database entities directly is quick, but then renaming a column breaks your clients, and a new `PasswordHash` column could leak to everyone.

Use a **DTO** (data transfer object), a type that exists only to define what goes over the wire:

```csharp
// Stored in the database
class User
{
    public int Id { get; set; }
    public string Email { get; set; } = "";
    public string PasswordHash { get; set; } = "";
    public bool IsAdmin { get; set; }
}

// What clients can send, and what they get back
record CreateUserRequest(string Email, string Password);
record UserResponse(int Id, string Email);
```

Separate input types also block **mass assignment**, where a caller adds `"isAdmin": true` to the body and the framework copies it onto the entity. `CreateUserRequest` has no such property, so there is nothing to copy it into.

## Return errors in one format

Pick one error shape for the whole API. There is a standard for it, **Problem Details** (RFC 9457), which ASP.NET Core supports directly:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://api.example.com/errors/validation",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": { "price": ["Price must be greater than 0."] }
}
```

RFCs are the documents that define internet standards. `type` identifies the kind of problem, so client code can test it without depending on the wording of `title`. `errors` is an extension: the standard lets you add your own fields.

- **Don't return `200` with an error inside.** Clients, retries, and monitoring all look at the status code.
- **Don't return stack traces.** They tell attackers about your system. Log the details, and return an id the caller can quote to support.

## Page large collections

`GET /books` is fine with 50 books and a problem with 5 million. Set a default page size and a maximum from the start, because adding a limit later breaks clients that expect everything.

**Offset paging** skips a number of rows: `GET /books?offset=40&limit=20`.

**Cursor paging** continues from a marker: `GET /books?limit=20&after=eyJpZCI6NDB9`. The marker, or **cursor**, encodes the last item seen.

| | Offset | Cursor |
| --- | --- | --- |
| Jump to page 50 | Yes | No |
| Deep pages | Slow. The database reads and discards the skipped rows | Fast, with an index on the sort column |
| Data changing while you page | Items can repeat or go missing | Stable |
| Good for | Admin tables, small sets | Feeds, large sets, public APIs |

Here is the "changing data" problem. The newest books come first, two per page:

```text
Page 1 (offset 0): [E, D]     remaining: C, B, A
Someone adds F.    The list is now F, E, D, C, B, A
Page 2 (offset 2): [D, C]     D appears twice
```

A cursor asks for "the items after D", so it returns `[C, B]` whatever was added at the front. This works only if the sort order is unique, so add the id as a tie-breaker: sort by date, then id. The cursor then has to hold both values.

## Safe retries for POST

A client sends `POST /orders`, and the connection drops before the reply. Was the order placed? The client can't tell. An **idempotency key** solves this: the client creates a unique value and sends the same one with every retry of that order.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as API
    C->>S: POST /orders, Idempotency-Key: 7f3a
    S->>S: Create order 91, store result under 7f3a
    S--xC: Response lost
    C->>S: Retry with Idempotency-Key: 7f3a
    S->>S: Key 7f3a already used
    S-->>C: 201 Created, order 91
```

The arrow ending in a cross is the lost reply. The retry gets the original answer, and only one order exists.

The server must save the key and the order in the same database transaction, with a unique constraint on the key. Checking first and inserting afterwards leaves a gap in which two simultaneous retries can both pass the check.

## Prevent lost updates

Ana and Ben both load a book priced at 40. Ana saves a new title. Ben saves a new price, along with the old title he loaded. Ana's change is gone, and nobody was told.

An **ETag** is a version label for a resource. The server sends it with the data, and the client sends it back when saving:

```http
GET /books/1
→ 200 OK
  ETag: "v7"

PUT /books/1
If-Match: "v7"
→ 412 Precondition Failed    (someone saved v8 in the meantime)
```

Ben's client can now reload the book and ask him what to do. This is **optimistic concurrency**: assume clashes are rare, take no locks, and detect a clash when saving.

## Changing an API without breaking clients

| Usually safe | Breaking |
| --- | --- |
| Adding an endpoint | Removing or renaming a field or endpoint |
| Adding an optional request field | Making an optional field required |
| Adding a response field | Changing a field's type or meaning |

Adding response fields is safe only if clients ignore fields they don't know, so say in your documentation that they must. New enum values can also surprise clients that handle a fixed list.

When a breaking change can't be avoided, publish a new **version**:

| Approach | Example | Trade-off |
| --- | --- | --- |
| In the URL | `/v2/books` | Easy to see, route, and test. The most common choice |
| In a header | `Api-Version: 2` | Clean URLs, but easy to forget and harder to test in a browser |
| In the query string | `/books?api-version=2` | Easy to test, but clutters every URL |

Every live version is code to run and fix, so make additive changes for as long as you can. When you retire a version, announce a date, watch who still calls it, and contact them.

## Long-running work

If a job takes minutes, don't hold the connection open. Reply `202 Accepted` with a URL where the client can check progress. The [next page](05-How-Responses-Arrive.md#accept-now-collect-later) covers this and the other ways a response can arrive, including streaming.

## Design checklist

- [ ] URLs are nouns, and methods carry the action
- [ ] Status codes match what happened
- [ ] Requests and responses use their own types, separate from database entities
- [ ] Every error has the same shape
- [ ] Every collection has a page limit
- [ ] A `POST` that matters can be retried safely
- [ ] Slow work returns `202` or streams, and doesn't leave the client hanging
- [ ] You know how you will release a breaking change
