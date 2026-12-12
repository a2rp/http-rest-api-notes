# Chapter 003 - Learn the Client-Server Model

## Goal

The client-server model separates the program asking for a service from the program providing it. Understanding this separation helps you follow a request, decide which side owns a responsibility, and diagnose where a failure might occur.

## The two main roles

A **client** starts a request. It could be a browser, mobile app, desktop program, command-line tool, or another server. A client knows how to form a request and how to use the response.

A **server** listens for requests. It receives them, checks whether they are valid and permitted, performs the requested work, and sends a response. The server may use storage or call other services while doing so.

```text
Client                                      Server
  |                                          |
  |------ request for /products/18 -------->|
  |                                          | validate and find product
  |<----- response with status and data -----|
```

For a typical HTTP exchange, the client initiates a request and the server sends a response. The roles describe responsibility in that exchange, not the physical size or location of each program.

## A server can also be a client

The same program can be a server in one exchange and a client in another. Consider an online shop:

1. A browser is a client of the shop's API.
2. The shop's API server is a server to the browser.
3. The shop server may call a payment service, so it becomes a client of that service.
4. The payment service responds as a server to the shop.

```text
Browser client -> Shop API server -> Payment service
Browser client <- Shop API server <- Payment service
```

This distinction is useful when tracing errors. A failed browser request may be caused by the browser, network, shop API, database, or a downstream service.

## What the client usually does

A client commonly:

- Collects user input.
- Chooses an endpoint and HTTP method.
- Adds headers and, when needed, a request body.
- Sends credentials according to the API's authentication rules.
- Reads the response status, headers, and body.
- Shows a useful result or error to the user.

The client should not assume every request succeeds. The server may reject invalid data, deny access, be temporarily unavailable, or return no matching resource.

## What the server usually does

A server commonly:

- Receives and parses the HTTP message.
- Checks authentication and authorization.
- Validates input and applies business rules.
- Reads or changes data.
- Returns a status code and a response representation.
- Records useful operational information without exposing secrets.

The server must validate important rules even if a client already checks them. A client can be modified or replaced, so client-side checks are helpful for user experience but are not a security boundary.

## Requests and responses cross a network

The client and server may run on the same machine, on different machines in one building, or in different regions. The network carries bytes between them. The client typically addresses a server by a hostname and path. Name resolution, connection setup, encryption, routing, and HTTP parsing all happen around the application logic.

```text
Application request
       |
       v
Name lookup -> network connection -> encrypted channel -> HTTP server
       ^                                                   |
       |---------------- response -------------------------|
```

The diagram simplifies real networking. The later chapters explain URLs, DNS, ports, TCP, and TLS separately.

## HTTP is stateless at the message level

HTTP messages do not automatically remember earlier messages. If a server needs to associate later requests with a signed-in user or shopping basket, the system needs an explicit mechanism, such as a cookie, session identifier, or token. The server can store state in a database or another store, but a new request still needs a way to identify the relevant context.

Stateless messages do not mean that the application has no stored data. They mean that each request must carry or refer to the context needed to handle it, rather than relying on an invisible conversation inside the HTTP protocol.

For example, these requests can each identify a page of results using explicit query parameters:

```text
GET /products?page=1
GET /products?page=2
```

Later chapters cover cookies, authentication, and pagination in detail.

## Separate responsibilities clearly

Suppose a user submits a new task with a blank title. The client can show an immediate message before sending the request. The server should also reject the blank title because another client might skip the browser check.

```text
Client check: helps a person correct the form quickly
Server check: protects the service's data and business rules
```

Both checks may exist, but the server owns final enforcement.

## Solved exercises

### Exercise 1: Identify each role

A command-line program requests a report from a service. Which one is the client?

**Solution:** The command-line program is the client because it starts the request. The service receiving the request is the server for that exchange.

### Exercise 2: Follow a downstream call

A shop API calls a delivery-rate service to calculate shipping. In the browser-to-shop exchange, what role does the shop API have? In the shop-to-delivery exchange, what role does it have?

**Solution:** It is the server in the browser-to-shop exchange. It is the client in the shop-to-delivery exchange because it starts that request.

### Exercise 3: Decide where validation belongs

A web form checks that a required name is not blank. Is that enough to protect the server from blank names?

**Solution:** No. The server must validate the name too. Client-side validation improves feedback, while server-side validation enforces the rule for every client.

## Solved coding challenge: Trace a profile update

**Challenge:** A user edits a profile in a phone app. Describe the client and server responsibilities in order. The app must send a name change and handle a rejected request.

**Solution:**

1. The phone app collects the new name and may check that it is not blank.
2. It sends an update request to the profile resource with the new value.
3. The server authenticates the caller, checks permission, validates the name, and applies the change if allowed.
4. The server returns a success response with the updated profile, or an error response explaining that the update was rejected.
5. The phone app checks the status and displays the updated profile or a helpful correction message.

One possible request shape is:

```http
PATCH /profiles/12 HTTP/1.1
Content-Type: application/json

{"displayName":"Asha Kumar"}
```

The exact authentication and response format depend on the API contract.

## Chapter checkpoint

- A client initiates a request. A server receives it and responds.
- One application can act as a client in one exchange and a server in another.
- Clients can improve feedback, but servers must enforce validation and access rules.
- HTTP messages do not automatically preserve conversational state between requests.
- Next, trace the full request-response cycle.

## References

- [MDN: HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
