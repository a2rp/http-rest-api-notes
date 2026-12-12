# Chapter 014 - Use Paths and Query Parameters

## Goal

An HTTP request target commonly contains a path and may include a query string. Paths often identify resources, while query parameters commonly refine a collection request. This chapter shows how to choose between them and how to handle values safely.

## Paths identify a route or resource

A path follows the host in a URL and often uses slash-separated segments:

```text
/v1/books
/v1/books/42
/v1/books/42/reviews
```

The examples suggest a book collection, one book, and reviews related to a book. The server defines the actual routing rules. A path does not perform an action by itself. The method is also needed.

```text
GET /v1/books/42   -> ask to retrieve a book
DELETE /v1/books/42 -> ask to delete a book
```

The same path can support several operations, depending on the API design and authorization rules.

## Resource identifiers in paths

An identifier helps select one resource:

```text
/v1/orders/8031
```

Treat identifiers as opaque unless the API contract defines their format. A client should not assume that an identifier is always an integer, sequential, or safe to modify.

Avoid placing secrets or sensitive personal data in paths. Paths can appear in logs, monitoring, and browser history.

## Query parameter structure

A query string begins with `?`. Parameters usually have a name and value. The `&` character separates parameters:

```text
/v1/books?author=sen&limit=20
```

This request supplies `author=sen` and `limit=20`. The API contract should explain allowed names, value types, defaults, and what happens when a value is invalid.

Common uses include:

- Filtering a collection, such as `?status=published`.
- Sorting results, such as `?sort=title`.
- Pagination, such as `?page=2&limit=20`.
- Search, such as `?q=quiet%20forest`.
- Requesting optional related data, when the API defines that feature.

These patterns are conventions. The API must document its actual behavior.

## Path or query?

Use a path segment when identifying a specific resource or a stable subresource. Use query parameters when refining or shaping a collection response.

```text
/books/42                 identifies one book
/books?author=sen         filters a collection
/books?sort=title         changes the collection order
```

There is no universal rule for every design. Favor consistency and clear documentation.

## Encode values correctly

Characters such as spaces, `&`, `?`, and `#` have structural meaning in a URL. If they appear as data, they need correct encoding for that component.

For example, a phrase `quiet & calm` must not cause `& calm` to be interpreted as another parameter. A URL-building library encodes the value safely:

```text
search value: quiet & calm
query parameter: ?q=quiet%20%26%20calm
```

Exact encoding may vary in its representation, but a correct encoder ensures the server can distinguish the value from URL separators. Avoid manual string concatenation with untrusted input.

## Repeated parameters and arrays

Some APIs allow repeated parameters:

```text
/books?tag=history&tag=art
```

Others use comma-separated values or another defined representation:

```text
/books?tag=history,art
```

Neither format should be assumed. Follow the API contract, especially for repeated keys, empty values, and duplicate parameters.

## Validate query parameters

Query parameters are supplied by clients, so servers should validate them. Examples:

- `limit` should have a sensible maximum.
- `sort` should allow only documented fields.
- A date range should use the documented date format.
- An unknown filter should be rejected or handled according to the contract.
- Search text should be treated as data, not as executable input.

Validation protects predictable behavior and can prevent excessive work. Clients should also handle validation errors and avoid silently assuming that the server applied a filter.

## A complete example

```http
GET /v1/books?author=sen&sort=title&limit=10 HTTP/1.1
Host: library.example.test
Accept: application/json
```

The path identifies the book collection. Query parameters request a filter, an order, and a page size. The server should validate the parameters and return a response that follows the contract.

## Solved exercises

### Exercise 1: Identify resource and filter

In `/products/15?include=reviews`, which part identifies the product and which part is a query parameter?

**Solution:** `/products/15` identifies product 15. `include=reviews` is a query parameter.

### Exercise 2: Pick a path or query

An API needs to identify one customer with ID `27`. Which is clearer: `/customers/27` or `/customers?id=27`?

**Solution:** `/customers/27` clearly identifies one customer resource. A query version can work if the API contract defines it, but the path form is a common resource-oriented design.

### Exercise 3: Safely include a search phrase

Why should a client use a URL builder for the phrase `tea & honey`?

**Solution:** The ampersand separates query parameters. A URL builder encodes it as data so the phrase is not accidentally split into multiple parameters.

## Solved coding challenge: Build a filtered collection request

**Challenge:** Write a request for open orders, sorted newest first, with at most 25 results. Show the method, path, and response preference.

**Solution:**

```http
GET /v1/orders?status=open&sort=createdAt&direction=desc&limit=25 HTTP/1.1
Host: shop.example.test
Accept: application/json
```

The API contract must define `createdAt`, `desc`, and the maximum allowed `limit`. The server should validate all values and cap the result size.

## Chapter checkpoint

- Paths commonly identify resources; query parameters commonly refine collections.
- The method and path together describe an operation.
- Use URL builders to encode user-provided values.
- Validate filters, sorting fields, and limits on the server.
- Document repeated parameter and default behavior.
- Next, compare the common HTTP methods.

## References

- [RFC 3986: URI Generic Syntax](https://www.rfc-editor.org/rfc/rfc3986)
