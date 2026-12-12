# Chapter 002 - Understand What an API Does

## Goal

An API is a boundary that lets one piece of software use capabilities or data offered by another. This chapter explains what that boundary contains, who uses it, and why applications benefit from a clear contract.

## API in everyday terms

Imagine a cafe. A customer chooses from a menu and tells an employee what they want. The employee passes the order to the kitchen and brings back the result. The customer does not need to enter the kitchen or know how each dish is prepared.

An application API has a similar boundary:

| Cafe idea | Software idea |
| --- | --- |
| Customer | Client application |
| Menu and ordering rules | API contract |
| Order | Request |
| Kitchen | Server and its internal services |
| Prepared meal or explanation | Response |

The comparison is only a teaching aid. Software requests must follow precise formats and rules.

## Client, server, and API

A **client** is a program that asks for information or an operation. It might be a phone application, a web page, a command-line program, or another server.

A **server** receives requests, applies its rules, and returns responses. It may read a database, call another service, or calculate a result before responding.

An **API** is the agreed interface between them. It tells clients how to make valid requests and explains the responses they may receive.

```text
Client -> API request -> Server performs an operation
Client <- API response <- Server reports the result
```

For example, a course application could ask for a course:

```http
GET /courses/7 HTTP/1.1
Host: learning.example
Accept: application/json
```

The server might return:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":7,"title":"Introductory Drawing","seats":12}
```

The client knows how to ask and how to interpret the response. It does not need direct access to the server's database tables.

## An API is a contract

A useful API contract answers questions such as:

- Which server and path should the client use?
- Which HTTP method is appropriate?
- What headers or request body are required?
- Which fields are accepted, and what types should they have?
- What does a successful response look like?
- What errors can occur, and how are they represented?
- What authentication is required?
- Are there limits, such as a maximum page size?

For an endpoint that creates a course, a small contract might say:

```text
Method: POST
Path: /courses
Request body: JSON object with a non-empty title
Success: status 201 and a JSON representation of the created course
Invalid title: status 400 and a clear error description
```

The contract is useful to both sides. A client developer can build against it, and a server developer can implement it. If either side changes the contract without coordinating, existing clients may break.

## API, web page, and database are different

A web page is a user-facing document. A client may display buttons, text, and images. An API is a program-facing interface that may provide the data used by that page.

A database stores or organizes data. It is usually an internal implementation detail. Clients should use the API contract instead of relying on the database's internal schema.

One service can offer several interfaces over the same data:

```text
Browser page ------\
Phone application --- API --- application rules --- database
Admin tool --------/
```

The API can enforce shared rules even when different clients use the service.

## Common API categories

- **Web APIs** use web protocols and are often accessed over HTTP.
- **Library APIs** are functions and types exposed by a software library.
- **Operating system APIs** let programs ask the operating system to perform tasks.
- **Device APIs** let software interact with hardware through a defined interface.

This course focuses on HTTP APIs and REST-style design.

## Why clear APIs matter

A clear API makes integration predictable. It can reduce duplicated work, keep internal details private, and let clients evolve separately from the server. Consistent names and responses also make debugging easier.

An API is not automatically good because it uses HTTP. Poorly chosen paths, unclear errors, inconsistent fields, or missing security rules can make an HTTP API difficult to use. The design should match the needs of its clients and the data it manages.

## Example: a task-list service

Suppose a task application has a server that stores tasks. It could expose a resource collection and individual resources:

```text
GET    /tasks       Read tasks
POST   /tasks       Create a task
GET    /tasks/23    Read task 23
PATCH  /tasks/23    Change part of task 23
DELETE /tasks/23    Remove task 23
```

An API contract should also describe details such as required fields, whether a task title can be blank, how dates are formatted, and what response appears when task 23 does not exist. Later chapters build these pieces carefully.

## Solved exercises

### Exercise 1: Identify client and server

A phone app requests the current list of a person's saved books. Which part is the client, and which part is the server?

**Solution:** The phone app is the client because it sends the request. The service receiving the request and returning the saved books is the server.

### Exercise 2: Find the contract detail

An API description says a request must include a JSON object with a `title` field and a successful creation returns status `201`. Name one input rule and one success rule.

**Solution:** The input rule is that the request body must be JSON and contain `title`. The success rule is that the server returns status `201` when it creates the resource successfully.

### Exercise 3: API or database?

Should a phone application depend directly on the server's database table names?

**Solution:** No. It should depend on the API contract. The server can then change its internal database design without requiring every client to know those internal details.

## Solved coding challenge: Describe a bookmark API contract

**Challenge:** Write a simple contract for adding a bookmark to a reading list. Specify method, path, required input, and a successful result.

**Solution:**

```text
Method: POST
Path: /bookmarks
Required JSON input: {"url":"https://reading.example/article/5","label":"Read later"}
Success: status 201 with the created bookmark's identifier and fields
```

This is a contract sketch, not a complete production API. A real design would also define authentication, URL validation, duplicate behavior, error responses, and privacy rules.

## Chapter checkpoint

- A client sends requests and a server responds.
- An API contract describes valid requests and expected results.
- A user-facing page, an API, and a database serve different roles.
- API clarity improves integration, maintenance, and debugging.
- Next, examine the client-server model and the path a request takes.

## References

- [MDN: HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
