# Chapter 001 - Follow the HTTP and REST API Learning Path

## Goal

In this course, you will learn how applications exchange information over the web and how to plan clear, dependable APIs. You will start with the shape of a request and response, then learn HTTP methods, status codes, JSON, REST resource design, authentication, security, testing, and deployment.

You do not need to know a programming language before starting. A little familiarity with files, folders, and using a web browser is enough. The examples use readable HTTP messages and small command-line requests. When a chapter includes code in a particular language, it will explain what the code expects.

## What is an API?

An API is a defined way for one program to ask another program to do something or provide information. Think of a weather application on a phone. The application sends a request asking for a forecast. A server receives it and sends back a response, often containing structured data.

```text
Phone application -> request for a forecast -> weather server
Phone application <- forecast data in a response <- weather server
```

The application does not need to know how the server stores its data. It needs to know the API's rules: where to send the request, which method to use, what information to include, and how to understand the response.

## What are HTTP and REST?

HTTP is a set of communication rules used by web clients and servers. A request names an action, gives a destination, and can include headers and a body. The server replies with a status code, headers, and sometimes a body.

REST is a way to organize an API around resources. A resource is a thing the application manages, such as a book, customer, or order. A REST-style API uses resource paths and HTTP methods to express actions.

For example, a library API might use:

```text
GET    /books       Read the collection of books
GET    /books/42    Read the book whose identifier is 42
POST   /books       Create a book
PATCH  /books/42    Change some fields of that book
DELETE /books/42    Remove that book
```

These are examples of a design. They do not connect to a live service.

## The learning sequence

The chapters build on one another:

1. **Communication basics** explain clients, servers, URLs, DNS, ports, TLS, and the request-response cycle.
2. **HTTP message basics** cover request and response structure, headers, bodies, content types, and JSON.
3. **Methods and status codes** show how to read data, create or update resources, remove resources, and report outcomes.
4. **REST design** helps you name resources, choose endpoints, model relationships, version APIs, and organize large result sets.
5. **Reliability and security** introduce validation, consistent errors, authentication, authorization, CORS, TLS, rate limits, caching, retries, and idempotency.
6. **Building and operating APIs** covers webhooks, files, documentation, testing, debugging, deployment, and a complete small project.

Each topic has its own chapter. The final practice chapters revisit the ideas through solved exercises, a quiz, a debugging checklist, and a study plan.

## A first request and response

Here is a small example request:

```http
GET /books/42 HTTP/1.1
Host: library.example
Accept: application/json
```

Read it from top to bottom:

- `GET` asks to read a resource.
- `/books/42` identifies the requested book.
- `HTTP/1.1` names the protocol version used in this example.
- `Host` identifies the server name.
- `Accept` says the client can handle a JSON response.

A successful response could look like this:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":42,"title":"The Quiet Forest","available":true}
```

The status `200` reports success. `Content-Type` describes the response body. The JSON body contains the book's fields. Later chapters explain every part in detail.

## How to study each chapter

1. Read the goal and the explanation before copying any examples.
2. Trace each request and response. Identify its method, path, headers, status, and body.
3. Try each exercise before reading its solution. The answer is included so you can check your reasoning.
4. Change one part of an example and predict the result before testing it.
5. Keep a small glossary of unfamiliar terms and revisit it as the course progresses.

When using a real service for practice, use only systems you own or have permission to test. The examples in these notes are designed for learning and should not be treated as permission to send requests to an unrelated service.

## Common beginner mix-ups

- **HTTP and REST are different ideas.** HTTP is a communication protocol. REST is an architectural style often used to design HTTP APIs.
- **A URL and an API are not the same thing.** A URL identifies a destination or resource. An API is the broader set of rules for interacting with a service.
- **A successful connection does not always mean a successful operation.** The response status and body tell you what the server reports.
- **JSON is data, not the transport protocol.** HTTP can carry JSON, text, images, or other content types.
- **A request is not only its body.** Method, path, headers, and body can all affect what the server does.

## Solved exercises

### Exercise 1: Identify the parts of a request

Given this request, name its method, resource path, and requested response format.

```http
GET /courses/7 HTTP/1.1
Host: school.example
Accept: application/json
```

**Solution:** The method is `GET`. The resource path is `/courses/7`. The client says it accepts `application/json` in the `Accept` header.

### Exercise 2: Choose a resource path

A reading application stores articles. What path could identify article number 18?

**Solution:** `/articles/18` is a clear path. It names the resource collection and then identifies one member of that collection.

### Exercise 3: Separate HTTP from REST

Which item is the communication protocol, and which item is the design style: HTTP or REST?

**Solution:** HTTP is the protocol. REST is the design style. A REST-style API commonly uses HTTP, but the terms do not mean the same thing.

## Solved coding challenge: Plan a tiny library API

**Challenge:** Design example requests for listing books, reading one book, creating a book, and removing a book. Include a sample JSON body for creating a book.

**Solution:**

```http
GET /books
GET /books/42
POST /books
Content-Type: application/json

{"title":"The Quiet Forest","author":"Mira Sen"}
DELETE /books/42
```

The collection path `/books` is used to list or create books. The item path `/books/42` identifies one book. The method distinguishes reading, creating, and deleting. In a real request, headers and message boundaries would be formatted according to the HTTP version being used.

## Chapter checkpoint

- An API defines how programs communicate.
- HTTP describes how clients and servers exchange requests and responses.
- REST organizes an API around resources and consistent interactions.
- A request can include a method, path, headers, and body.
- A response includes a status and may include headers and a body.
- The next chapter explains what APIs do in more depth.

## References

- [MDN: HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
