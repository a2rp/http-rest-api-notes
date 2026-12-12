# Chapter 030 - Filter, Sort, and Search Results

## Goal

Collection endpoints often need to return only relevant records and place them in a useful order. Query parameters can express filters, sorting, and search. This chapter explains common patterns and the server rules needed to keep them safe and predictable.

## Filtering selects records

A filter narrows a collection using a field or condition:

```http
GET /v1/tasks?status=open HTTP/1.1
Host: tasks.example.test
Accept: application/json
```

The server returns tasks whose status matches `open`, if that value is supported. Another filter might select a date range or owner. The API should define each parameter, accepted values, and how multiple filters combine.

## Sorting sets result order

A sort parameter can select an allowed field:

```text
/v1/tasks?sort=createdAt
```

Direction may be expressed with a separate parameter or a documented prefix:

```text
/v1/tasks?sort=createdAt&direction=desc
```

The API should allowlist sortable fields. Do not pass arbitrary client text directly into a database query. Add a stable tie-breaker so records with equal sort values have a predictable order.

## Search looks for a match

A search parameter can carry a term:

```text
/v1/books?q=quiet%20forest
```

Define whether search is case-sensitive, which fields are searched, how accents and partial matches behave, and what happens for an empty term. Search text is untrusted input and should be processed as data, not executable syntax.

## Combine with pagination

Filtering, sorting, and pagination often work together:

```http
GET /v1/orders?status=open&sort=createdAt&direction=desc&limit=25 HTTP/1.1
Host: shop.example.test
Accept: application/json
```

The server should apply the filter and stable ordering before selecting the page. If the order or filters change, a cursor may no longer be valid. The API contract should explain this behavior.

## Validate parameters

Servers should validate:

- Filter values are in the allowed set.
- Sort fields are explicitly supported.
- Direction is a documented value such as `asc` or `desc`.
- Page sizes are positive and bounded.
- Search strings have reasonable size limits.
- Date and numeric values use the documented format.
- Repeated or unknown parameters behave consistently.

Invalid parameters can produce a clear client error with safe details. Silently ignoring an unsupported filter can mislead a client into believing a result is narrower than it is.

## Avoid leaking sensitive filter values

Query strings may appear in logs, browser history, and monitoring. Do not place passwords, access tokens, or highly sensitive personal information in search parameters. For a sensitive search operation, consider a carefully designed request body and document its semantics, while remembering that a body is not automatically private without HTTPS and proper handling.

## Avoid unbounded and expensive queries

Filters and search can trigger expensive database work. Use indexes where appropriate, cap result sizes, enforce timeouts, and rate-limit abusive traffic. Avoid exposing arbitrary field names or operators to callers unless they are safely constrained.

## Solved exercises

### Exercise 1: Add a filter

Write a query string that requests active customers.

**Solution:** One possible form is `?status=active`, assuming the API defines `status` and the `active` value.

### Exercise 2: Prevent arbitrary sort injection

Why should a server allowlist values for `sort` instead of inserting any client-provided string into a database query?

**Solution:** Arbitrary values can cause invalid or unsafe query construction. An allowlist restricts sorting to documented fields and lets the server map each field safely.

### Exercise 3: Stable ordering

Several orders share the same `createdAt` value. What can the API add to keep pagination order deterministic?

**Solution:** Add a stable unique tie-breaker, such as the order ID, to the sort order.

## Solved coding challenge: Build a collection request

**Challenge:** Request open tasks assigned to user 18, sorted by due date ascending, with a maximum page size of 30. Include the expected response format.

**Solution:**

```http
GET /v1/tasks?status=open&assigneeId=18&sort=dueDate&direction=asc&limit=30 HTTP/1.1
Host: tasks.example.test
Accept: application/json
```

The API must document the filter names and sort rules, validate the values, cap the page size, and define how ties in due date are ordered.

## Chapter checkpoint

- Filters narrow a collection, sorting controls order, and search locates matches.
- Query parameters should have documented names, types, defaults, and errors.
- Allowlist sort fields and validate all parameter values.
- Use stable ordering with pagination and cap expensive requests.
- Keep secrets and highly sensitive data out of URLs.
- Next, validate API inputs consistently.

## References

- [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/)
