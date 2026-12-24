# Securing an API

[← Web APIs](../README.md) | [Previous: APIs in Python](07-APIs-in-Python.md) | [Next: Running an API in production →](09-Running-an-API-in-Production.md)

**The short version:** use HTTPS, let an existing identity provider handle sign-in, and check on every request that the caller may touch that particular record. The rest of this page explains how and why.

Assume anyone can call your API with any input. A button hidden in your app hides nothing, because an attacker sends requests directly and never opens the app. Every rule must be enforced on the server.

## Two separate questions

- **Authentication**: who are you? Failure returns `401`.
- **Authorization**: are you allowed to do this? Failure returns `403`.

At a hotel, showing your passport at the desk is authentication. Your key card opening room 412 but not 413 is authorization.

## Start with HTTPS

**HTTPS** is HTTP inside an encrypted **TLS** connection. Without it, anyone on the network path can read tokens and change data. Every method below depends on it.

## Ways to authenticate

| Method | How it works | Good for | Weakness |
| --- | --- | --- | --- |
| **API key** | A long secret string sent with each request | Server-to-server calls, usage tracking | Identifies an app, not a person. Often lives until someone revokes it |
| **Session cookie** | The server remembers the login, and the browser sends a cookie | A website and API on the same domain | Needs protection against CSRF |
| **Bearer token** (often a JWT) | A short-lived token sent in the `Authorization` header | Mobile apps, single-page apps, microservices | Anyone holding it can use it |
| **Mutual TLS** | Both sides present certificates | High-trust links between systems | Certificates to issue and rotate |

**CSRF** (cross-site request forgery) is when another website makes a user's browser send a request to yours, and the browser attaches the cookie automatically.

Never put a secret API key in browser code or a mobile app. Anything you ship to a user's device can be extracted.

## OAuth 2.0 and OpenID Connect

**OAuth 2.0** lets an app get limited access to an API on a user's behalf without seeing their password. **OpenID Connect** (OIDC) adds a standard way to learn who the user is. "Sign in with Google" uses OIDC.

```mermaid
sequenceDiagram
    participant U as User
    participant A as App
    participant I as Identity provider
    participant S as Your API
    U->>A: Click sign in
    A->>I: Redirect with a PKCE challenge
    U->>I: Enter password and approve
    I-->>A: One-time code
    A->>I: Exchange code and PKCE verifier
    I-->>A: Access token
    A->>S: Request with the access token
    S->>S: Check the token
    S-->>A: Data
```

An **identity provider** is a service that stores accounts and handles sign-in. This sequence is the **authorization code flow**. In words:

1. The app sends the user to the identity provider's own page, so the app never sees the password.
2. After sign-in, the provider sends the app a short-lived, one-time code.
3. The app swaps the code for an **access token**, a string that proves it may call your API.
4. The app sends that token with every request.

Why a code first, and not the token directly? The code travels through the browser's address bar, where it could leak. **PKCE** (Proof Key for Code Exchange) makes a leaked code useless. The app invents a random secret, the verifier, and sends only a hash of it at the start, the challenge. To swap the code, it must show the original secret, which a thief doesn't have.

Use an existing identity provider, such as Microsoft Entra ID, Auth0, or Keycloak, instead of writing your own. Password storage, resets, and multi-factor login are easy to get wrong.

## What is inside a JWT

A **JWT** (JSON Web Token) has three parts separated by dots: `header.payload.signature`. Decoded, the payload looks like this:

```json
{
  "iss": "https://login.example.com",
  "aud": "books-api",
  "sub": "user-42",
  "scope": "books.read",
  "exp": 1798113600
}
```

Each entry is a **claim**, a statement about the caller. The signature proves that the identity provider issued the token and that nobody changed it.

**Signed doesn't mean encrypted.** The payload is only Base64url-encoded, so anyone holding the token can read it. Base64url is a way of writing data as plain text, and it hides nothing. Don't put secrets in it.

The API must check:

1. The signature, using the provider's public key
2. `iss`, the issuer: is it the provider you trust?
3. `aud`, the audience: was this token made for your API?
4. `exp`, the expiry time: is it still valid?

A library does this for you. In ASP.NET Core, with the `Microsoft.AspNetCore.Authentication.JwtBearer` package:

```csharp
builder.Services.AddAuthentication()
    .AddJwtBearer(options =>
    {
        options.Authority = "https://login.example.com";
        options.Audience = "books-api";
    });
builder.Services.AddAuthorization();

var app = builder.Build();

app.MapGet("/books", (BookStore store) => store.All())
   .RequireAuthorization();
```

Because the API can check a JWT without asking the provider, a stolen token usually works until it expires. Keep access tokens short-lived, often 5 to 60 minutes, and use a **refresh token** to get new ones.

## Check ownership on every request

The most common serious API flaw has a long name: **broken object level authorization** (BOLA). It is first in the OWASP API Security Top 10 (2023 edition), a widely used list of API risks. The caller is signed in, but the code never checks whether the record belongs to them.

```csharp
// Wrong: any signed-in user can read any order by changing the id
app.MapGet("/orders/{id:int}", (int id, OrderStore store) =>
    store.Find(id) is { } order ? Results.Ok(order) : Results.NotFound())
   .RequireAuthorization();

// Right: the order must belong to the caller
app.MapGet("/orders/{id:int}", (int id, ClaimsPrincipal user, OrderStore store) =>
{
    var userId = user.FindFirstValue(ClaimTypes.NameIdentifier);
    var order = store.Find(id);
    return order is not null && order.OwnerId == userId
        ? Results.Ok(order)
        : Results.NotFound();
}).RequireAuthorization();
```

`ClaimsPrincipal` is the signed-in caller, and `NameIdentifier` is their user id, taken from the token's `sub` claim. The URL is the same in both versions. Only the ownership check changed.

Returning `404` for someone else's order avoids confirming that it exists. Random ids (GUIDs) make guessing harder but don't replace the check, because ids leak through links and logs.

## CORS

You usually meet CORS as an error in the browser console: your web page calls your API, the API works in `curl`, and the browser refuses.

Browsers stop JavaScript on one **origin** (scheme, host, and port) from reading responses from another. **CORS** (cross-origin resource sharing) is how your API tells the browser which origins may do so.

```mermaid
sequenceDiagram
    participant B as Browser (app.example.com)
    participant S as api.example.com
    B->>S: OPTIONS /books/1 (preflight)
    S-->>B: Allow origin app.example.com
    B->>S: PUT /books/1
    S-->>B: 200 OK
```

The first request is a **preflight**. Browsers send it before requests that an ordinary HTML form couldn't make. Simpler requests, such as a plain `GET`, go straight to your API and run there. The browser only hides the response from the page.

CORS is often mistaken for API protection. It is a rule browsers follow, so `curl`, servers, and attackers' scripts ignore it. It relaxes a browser restriction for sites you trust. It doesn't authenticate anyone.

## Other common holes

| Risk | What happens | Defense |
| --- | --- | --- |
| **Injection** | Input is run as part of a SQL query or command | Parameterized queries, or an ORM (a library that maps objects to tables) |
| **Mass assignment** | A caller sets fields they shouldn't, such as `isAdmin` | [Separate request types](04-Designing-a-REST-API.md#keep-the-contract-separate-from-the-database) |
| **Excessive data exposure** | The API returns everything and trusts the app to hide it | Separate response types |
| **SSRF** (server-side request forgery) | Your server fetches a URL chosen by the caller, reaching internal systems | An allowlist of hosts |
| **No resource limits** | A few callers exhaust the server | [Rate limits](09-Running-an-API-in-Production.md#rate-limiting), page limits, body size limits |
| **Leaked secrets** | Keys are committed to Git | A secret manager. If a key leaks, replace it, because it stays in Git history |

## Security checklist

- [ ] HTTPS everywhere
- [ ] Endpoints require authentication unless deliberately public
- [ ] Every request for a record checks that the caller may access it
- [ ] Input is validated on the server
- [ ] Errors reveal no internal details
- [ ] Secrets are outside the source code
- [ ] Rate limits are on, especially for login
