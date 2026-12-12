# Chapter 023 - Understand REST Constraints

## Goal

REST is an architectural style for distributed systems. It is more than using JSON and nouns in URL paths. This chapter introduces the constraints that shape REST, explains what they encourage, and distinguishes REST from informal API conventions.

## What REST means

REST stands for Representational State Transfer. A client interacts with resources by exchanging representations through a uniform interface. The server owns the resource state. The client receives or sends a representation that describes or changes that state according to the interface rules.

For example, a client might retrieve a representation of a book resource:

```http
GET /books/42 HTTP/1.1
Host: library.example.test
Accept: application/json
```

The response representation may include a book identifier, title, and availability. The database schema behind the service is not the resource representation itself.

## The REST constraints

### Client-server separation

The user interface and data service have separate responsibilities. The client handles interaction, while the server manages resources and business rules. This separation allows the client and server to evolve independently when they honor the same interface.

### Stateless communication

Each request carries the information needed to understand and process it. The server does not rely on an invisible conversational state from a previous request. The server may still store resource data and sessions. The request must identify the relevant context according to the interface.

### Cacheable responses

Responses should indicate whether they may be cached. Caching can improve performance and reduce repeated work, but private or frequently changing data needs appropriate restrictions.

### Uniform interface

Clients and servers interact through consistent resource identification, representations, messages, and semantics. HTTP methods and status codes can provide a common vocabulary for HTTP APIs.

The uniform interface is one of REST's key ideas. It is not simply a naming rule that all paths must use nouns. It involves consistent interaction semantics and representations.

### Layered system

A client may interact through intermediaries such as proxies, gateways, or load balancers without needing to know the full internal architecture. Each layer should preserve the interface behavior expected by the next participant.

### Code on demand, optionally

REST allows a server to provide executable code to a client as an optional constraint. This is uncommon in many JSON APIs and is not required for every REST system.

## Resource and representation

A **resource** is an identified concept or entity, such as a book or order. A **representation** is a format carrying information about that resource at a point in time.

```text
Resource: book 42
Representation: JSON fields describing its title and availability
```

The same resource can potentially have different representations, such as JSON or another media type. The `Accept` request header and `Content-Type` response header can participate in that exchange.

## REST versus common conventions

Many APIs are called REST APIs because they use HTTP, JSON, and resource-like URLs. A truly RESTful system follows the architectural constraints, including a uniform interface and, in the strict model, hypermedia-driven transitions. In everyday engineering, the label is often used more loosely.

When documenting an API, describe its actual behavior rather than relying only on the word REST. State the methods, paths, schemas, links, authentication rules, and status responses clients can expect.

## REST is not a requirement for every service

REST can be a useful design style, but it is not the only way to build a network API. Some systems use remote procedure calls, message queues, event streams, or other patterns. Choose an approach based on client needs, operation semantics, performance, and maintainability.

Even within a REST-style HTTP API, a process-oriented operation may need a clearly documented action endpoint. The goal is to make the contract understandable, not to force every operation into an artificial resource pattern.

## Example: order lifecycle

A shop can model an order as a resource:

```text
GET   /orders/8031      read an order
PATCH /orders/8031      change allowed order fields
```

The service must define which fields can change and when. A client should not assume that every field can be freely updated. State transitions such as cancellation can be represented as a documented operation, possibly with domain-specific constraints and authorization.

## Solved exercises

### Exercise 1: Is JSON enough to make an API RESTful?

An API uses JSON but has inconsistent methods, undocumented state, and no defined interaction rules. Is JSON alone enough to make it RESTful?

**Solution:** No. JSON is a representation format. REST includes architectural constraints such as client-server separation, stateless communication, cacheability, a uniform interface, and a layered system.

### Exercise 2: Resource or representation?

An order with identifier 8031 is stored by a service. The JSON object returned by the service is which concept?

**Solution:** The order is the resource. The JSON object is a representation of that resource.

### Exercise 3: Does stateless mean no database?

Does REST's stateless communication constraint mean the server cannot store orders?

**Solution:** No. The server can store resource state. Stateless communication means a request carries the context needed to understand it rather than relying on hidden conversational state from previous requests.

## Solved coding challenge: Review an API design claim

**Challenge:** A teammate says, “Our API is RESTful because every response is JSON.” Write a short correction with two additional properties to consider.

**Solution:**

```text
JSON only describes a data representation format. To evaluate a REST design, also check whether client and server responsibilities are separated, requests are self-contained, responses define caching behavior, and the interface uses consistent resource and interaction semantics.
```

Any two of those properties improve the explanation. A complete review would consider all relevant constraints and describe the actual API contract.

## Chapter checkpoint

- REST is an architectural style, not a synonym for JSON.
- Clients interact with resources through representations and a uniform interface.
- Client-server separation, stateless communication, caching, and layering are core constraints.
- Code on demand is optional.
- Describe actual API behavior instead of relying on a loose label.
- Next, learn how to model API resources.

## References

- [Fielding: Architectural Styles and the Design of Network-based Software Architectures](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm)
