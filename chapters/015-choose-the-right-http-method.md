# Chapter 015 - Choose the Right HTTP Method

## Goal

An HTTP method describes the kind of operation a client requests. A consistent method choice makes an API easier to understand and helps clients, caches, and intermediaries behave correctly. This chapter introduces the main methods before later chapters study each one in detail.

## Method overview

| Method | Common intent | Example target |
| --- | --- | --- |
| `GET` | Retrieve a representation | `/books/42` |
| `HEAD` | Retrieve response metadata without the representation body | `/books/42` |
| `POST` | Submit data for processing or create under a collection | `/books` |
| `PUT` | Replace a resource representation at a known target | `/books/42` |
| `PATCH` | Apply a partial change to a resource | `/books/42` |
| `DELETE` | Request removal of a resource | `/books/42` |
| `OPTIONS` | Ask which communication options are available | `/books` |

The API contract may define additional details, but it should preserve the method semantics clients expect.

## Methods are not just labels

Choosing the right method affects how a client can reason about the request. For example, a client can usually retry a `GET` after a temporary connection problem because it is intended to retrieve data without changing the resource. Retrying a create operation may create duplicates unless the API provides an idempotency mechanism.

Methods also affect caching and browser behavior. A server should not use `GET` to trigger an unexpected destructive action. A link or crawler may fetch a URL automatically, so a safe retrieval method must not secretly delete data.

## Read versus change

Read operations commonly use `GET`:

```http
GET /books/42 HTTP/1.1
Host: library.example.test
Accept: application/json
```

Creation commonly uses `POST` on a collection:

```http
POST /books HTTP/1.1
Host: library.example.test
Content-Type: application/json

{"title":"The Quiet Forest"}
```

Replacement and partial changes commonly use `PUT` and `PATCH` on a known resource path. Removal commonly uses `DELETE`:

```http
DELETE /books/42 HTTP/1.1
Host: library.example.test
```

The API contract defines the exact resource behavior and response shape.

## Safe and idempotent ideas

A **safe** method is intended not to change the server's state as its requested operation. `GET` and `HEAD` are safe by design.

An **idempotent** method has the same intended effect when the same request is repeated. `PUT` and `DELETE` are defined as idempotent in HTTP semantics. `POST` is not generally idempotent. These terms describe intended effects, not whether a server records logs or metrics for each request.

Idempotence matters when a client does not know whether a request completed. If a connection ends before a response arrives, an idempotent operation is generally safer to repeat than a non-idempotent create request. Real retry behavior still needs care and is covered in a later chapter.

## Do not overload a method

Avoid designs such as:

```text
GET /delete-book?id=42
```

This uses a retrieval method to perform a destructive action. It can be triggered by prefetching, crawlers, or accidental navigation. A more appropriate design is:

```http
DELETE /books/42
```

The method communicates intent and supports safer tooling behavior.

## Request bodies and methods

Some methods commonly carry a body, such as `POST`, `PUT`, and `PATCH`. A `GET` body is not a reliable general-purpose way to pass API filters. Use the query string for retrieval parameters when the API contract defines that design.

Do not infer the full behavior solely from whether a body exists. Follow the method semantics and endpoint contract.

## Solved exercises

### Exercise 1: Pick a method to read a book

Which method is normally used to retrieve `/books/42`?

**Solution:** `GET` is the normal method for retrieving a representation.

### Exercise 2: Pick a method to create an item

A client submits a new book to the collection `/books`. Which method is commonly used?

**Solution:** `POST` is commonly used to create a resource under a collection or submit data for processing.

### Exercise 3: Spot the unsafe design

An API deletes an account when a client opens `GET /account/delete`. Why is this a poor design?

**Solution:** `GET` is intended to be safe. Browsers and intermediaries may fetch URLs automatically. A destructive operation should use an appropriate method and protection, such as authorization and confirmation rules.

## Solved coding challenge: Map actions to methods

**Challenge:** Choose a method and target for viewing all books, viewing book 42, creating a book, partially changing its title, and removing it.

**Solution:**

```text
GET    /books       view the collection
GET    /books/42    view one book
POST   /books       create a book
PATCH  /books/42    change part of one book
DELETE /books/42    request removal of one book
```

The exact request body, response statuses, and permissions belong in the API contract.

## Chapter checkpoint

- Methods communicate the requested operation.
- Use `GET` for retrieval and do not attach destructive side effects to it.
- `POST`, `PUT`, `PATCH`, and `DELETE` represent different change patterns.
- Safe and idempotent describe different properties.
- Next, focus on `GET` and `HEAD`.

## References

- [RFC 9110: HTTP Methods](https://www.rfc-editor.org/rfc/rfc9110#name-methods)
