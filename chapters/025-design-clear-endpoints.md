# Chapter 025 - Design Clear Endpoints

## Goal

An endpoint combines a route with supported request behavior. Clear endpoints help clients find resources, choose methods, and predict responses. This chapter presents practical naming patterns and common design mistakes.

## Endpoint means route plus behavior

An endpoint is often described as an HTTP method and a path together:

```text
GET /v1/books/42
```

The method says what kind of operation is requested. The path identifies the target. The API contract adds accepted headers, parameters, request schema, authentication requirements, and response behavior.

The same path can support several methods:

```text
GET    /v1/books/42
PATCH  /v1/books/42
DELETE /v1/books/42
```

Each method may require different permission and input rules.

## Use stable resource-oriented names

Collection paths commonly use plural nouns:

```text
/v1/books
/v1/orders
/v1/customers
```

An individual resource adds an identifier:

```text
/v1/books/42
```

Use consistent naming across related resources. Avoid switching between singular and plural forms without a reason.

## Use path segments for hierarchy carefully

Nested paths can express relationships:

```text
/v1/books/42/reviews
```

This identifies reviews associated with book 42. Deep nesting can make routes long and can imply ownership that may not match the domain. If reviews are independently addressable, an API may also provide `/reviews/9`.

Keep nesting shallow and meaningful. A nested path should help identify a relationship, not reveal every level of internal storage.

## Use query parameters to shape collections

Filtering, sorting, searching, and pagination often belong in query parameters:

```text
/v1/orders?status=pending&limit=20
```

The endpoint contract should define accepted parameters, allowed values, defaults, and invalid-input behavior. Use a URL builder to encode dynamic values.

## Avoid action names for standard CRUD

For common resource operations, let the method express the action:

```text
POST /v1/books       create a book
DELETE /v1/books/42  request deletion
```

Avoid patterns such as:

```text
/v1/deleteBook?id=42
/v1/getBooks
```

They duplicate the method's meaning and make consistency harder. Domain operations that are not ordinary CRUD can still have explicit operation routes when their purpose is clear and documented.

## Versioning in paths

Some APIs include a major version prefix:

```text
/v1/books
```

Versioning strategy is a broader design choice. If a path version is used, keep it consistent and plan how clients will migrate. A version label alone does not guarantee compatibility.

## Naming details

- Use lower-case path segments for consistency.
- Use hyphens when a multiword segment needs separation, if that matches the API convention.
- Avoid file extensions unless they have a defined purpose.
- Avoid verbs in standard resource paths when the HTTP method already expresses the operation.
- Do not encode private implementation names in public routes.
- Keep identifiers as path values and validate them on the server.

Consistency matters more than any one naming style. Document the chosen rules and apply them across the API.

## Security and route design

A route does not grant access. The server must check permission for the target resource and requested operation. Do not rely on unpredictable identifiers as the only protection. Also consider whether a path reveals personal information or sensitive business data in logs.

If access policy differs across methods, document it. Reading a resource may be allowed to a broader audience than editing or deleting it.

## Solved exercises

### Exercise 1: Improve an action route

Replace `/getOrder?id=8031` with a clearer resource-oriented endpoint.

**Solution:** `GET /v1/orders/8031` clearly uses the method for retrieval and the path for the specific order.

### Exercise 2: Choose a collection filter

An API retrieves only published books. Should `published` usually be part of the resource path or a collection query parameter?

**Solution:** A query such as `/v1/books?status=published` is a common way to filter a collection, if the API contract defines it.

### Exercise 3: Does a hard-to-guess ID secure the route?

If an order ID is a random string, can the server skip authorization checks?

**Solution:** No. A hard-to-guess identifier is not a permission check. The server must authenticate and authorize each protected operation.

## Solved coding challenge: Design an order endpoint set

**Challenge:** Design endpoints to list orders, read order `8031`, create an order, change its delivery note, and delete it. Use consistent resource paths.

**Solution:**

```text
GET    /v1/orders
GET    /v1/orders/8031
POST   /v1/orders
PATCH  /v1/orders/8031
DELETE /v1/orders/8031
```

The `PATCH` request should include only the allowed delivery-note field. The server should verify the caller's permission and define the response and error behavior for every operation.

## Chapter checkpoint

- An endpoint pairs a method with a path and a documented contract.
- Use consistent resource names and identifiers.
- Use query parameters to shape collections.
- Avoid action names for standard CRUD operations.
- Routes do not replace authentication or authorization.
- Next, map CRUD operations to HTTP methods.

## References

- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines/blob/vNext/Guidelines.md)
