# Glossary

[← Web APIs](../README.md) | [Previous: Running an API in production](09-Running-an-API-in-Production.md)

Look a term up here when you meet one you don't know. The links go to the full explanation.

| Term | Meaning |
| --- | --- |
| **API** | A defined set of operations one program offers to others. [More](../README.md#what-is-an-api) |
| **API gateway** | A server in front of several APIs that handles shared work. [More](09-Running-an-API-in-Production.md#api-gateways) |
| **Authentication** | Establishing who the caller is. [More](08-Securing-an-API.md#two-separate-questions) |
| **Authorization** | Deciding what the caller may do. [More](08-Securing-an-API.md#two-separate-questions) |
| **Backpressure** | A slow receiver makes the sender wait, so unsent data doesn't pile up. [More](05-How-Responses-Arrive.md#what-changes-when-you-stream) |
| **Binding** | Filling a handler's parameters from the request. [More](06-APIs-in-DotNet.md#version-1-minimal-api) |
| **Body** | The data part of a request or response. |
| **Buffering** | Collecting the whole response before sending it. [More](05-How-Responses-Arrive.md#streaming-a-response) |
| **Cache** | A stored copy, kept to avoid fetching or computing something again. [More](09-Running-an-API-in-Production.md#caching) |
| **Callback** | A request the server makes to the client's URL when work is done. [More](05-How-Responses-Arrive.md#callbacks-instead-of-polling) |
| **CDN** | Content delivery network: servers around the world that keep copies of responses close to users. |
| **Client** | The program making the request. |
| **Contract** | The documented promise about requests and responses. |
| **CORS** | Rules telling a browser which other sites may read your API's responses. [More](08-Securing-an-API.md#cors) |
| **CRUD** | Create, read, update, delete. |
| **Dependency injection** | The framework creates the objects your code needs and passes them in. [More](06-APIs-in-DotNet.md#version-1-minimal-api) |
| **DTO** | A type that exists only to define what goes over the wire. [More](04-Designing-a-REST-API.md#keep-the-contract-separate-from-the-database) |
| **Endpoint** | A method and path together, such as `GET /books`. [More](01-How-Web-APIs-Work.md#the-life-of-a-request) |
| **Handler** | The code that runs for an endpoint. |
| **Header** | Extra information about a request or response, as a name and value. |
| **Idempotent** | Repeating the request leaves the server in the same state as sending it once. [More](01-How-Web-APIs-Work.md#methods) |
| **JSON** | A text format for data, and the usual one for web APIs. [More](01-How-Web-APIs-Work.md#json) |
| **JWT** | A signed token carrying facts about the caller. [More](08-Securing-an-API.md#what-is-inside-a-jwt) |
| **Latency** | How long a request takes. |
| **Load balancer** | A server that spreads requests across several copies of your API. |
| **Middleware** | Components every request passes through before reaching a handler. [More](06-APIs-in-DotNet.md#how-a-request-travels) |
| **OpenAPI** | A standard file format describing an HTTP API. [More](09-Running-an-API-in-Production.md#documentation-with-openapi) |
| **Polling** | Asking repeatedly whether something has changed or finished. [More](05-How-Responses-Arrive.md#accept-now-collect-later) |
| **Proxy** | A server that passes requests on to another server. |
| **Rate limit** | A cap on how many requests a caller can make in a period. [More](09-Running-an-API-in-Production.md#rate-limiting) |
| **Resource** | A thing with its own URL, such as one book. [More](03-Choosing-an-API-Style.md#rest) |
| **Serialization** | Turning an object into text or bytes for sending. **Deserialization** is the reverse. |
| **Server** | The program answering the request. |
| **Status code** | A three-digit number saying how a request went. [More](01-How-Web-APIs-Work.md#status-codes) |
| **SSE** | Server-Sent Events: a response that stays open while the server adds events. [More](03-Choosing-an-API-Style.md#server-sent-events) |
| **Streaming** | Sending a response in pieces as each one is ready. [More](05-How-Responses-Arrive.md#streaming-a-response) |
| **Throughput** | How many requests a server handles in a given time. |
| **Token** | A string that proves the caller has been granted access. |
| **Webhook** | A request another system sends to your URL when something happens. [More](03-Choosing-an-API-Style.md#webhooks) |
