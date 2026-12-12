# Chapter 029 - Paginate Large Collections

## Goal

Returning every matching record in one response can be slow, expensive, and difficult for clients to handle. Pagination divides a collection into smaller pages. This chapter compares offset and cursor approaches and explains how to make pagination predictable.

## Why paginate?

Imagine a service has hundreds of thousands of orders. A request for every order could use too much memory, take a long time, and transfer data the client does not need. Pagination limits each response and lets the client request additional results when needed.

## Page and limit parameters

A simple offset pattern uses a page number and page size:

```http
GET /v1/orders?page=2&limit=20 HTTP/1.1
Host: shop.example.test
Accept: application/json
```

Here `page=2` and `limit=20` ask for a particular slice, according to the API's indexing convention. APIs may use zero-based pages, one-based pages, or an offset directly. Document the convention.

The server should impose a maximum page size. A caller should not be able to request an unlimited response by setting a very large `limit`.

## Offset pagination

An offset design skips a number of matching records:

```text
GET /v1/orders?offset=20&limit=10
```

It can be easy to understand and works well for many moderate datasets. However, large offsets can be expensive for a database, and changes to the collection between requests can shift records. A client may see duplicates or miss items when new data arrives near the beginning.

## Cursor pagination

A cursor design returns a token that points to the next position in an ordered result set:

```http
GET /v1/orders?limit=10 HTTP/1.1
```

Possible response:

```json
{
  "items": [{"id":"ord-101","createdAt":"2026-12-01T10:00:00Z"}],
  "nextCursor": "opaque-cursor-value"
}
```

The client requests another page using the cursor:

```text
GET /v1/orders?limit=10&cursor=opaque-cursor-value
```

Treat a cursor as opaque. Do not decode it or construct one yourself. It may encode a position, ordering values, or server-side state. Avoid putting private information in a cursor unless it is appropriately protected.

## Stable ordering matters

Pagination requires a consistent order. If several records have the same sort field, add a stable tie-breaker such as a unique identifier. Otherwise, records can change position between pages even when no new data is inserted.

For example, ordering orders only by `createdAt` may be ambiguous if several orders share a timestamp. A stable ordering could use `createdAt` and then a unique ID.

## Next links and metadata

A response can include a next link, a next cursor, or page metadata:

```json
{
  "items": [],
  "next": "/v1/orders?cursor=opaque-cursor-value"
}
```

Links can reduce client-side URL construction. The API should explain whether no next value means the collection is complete, whether a total count is included, and whether that count is exact.

## Pagination and filters

Keep the same filters and ordering while moving between pages. If a cursor is tied to a specific query, the server should reject or ignore a cursor used with incompatible filters according to the contract.

If the client changes its search term or sort order, it should usually start a new pagination sequence rather than reuse an old cursor.

## Solved exercises

### Exercise 1: Calculate an offset

Using one-based page numbers and a page size of 10, what offset begins page 3?

**Solution:** `(page - 1) * pageSize`, which is `(3 - 1) * 10 = 20`. The request can use `offset=20&limit=10` if that is the API's convention.

### Exercise 2: Why cap limit?

Why should a server cap a requested page size?

**Solution:** A cap prevents a client from requesting an excessively large response that consumes too much memory, database work, or network capacity.

### Exercise 3: Can the client edit a cursor?

The API returns cursor `abc123`. Should the client increment it or infer its meaning?

**Solution:** No. The client should treat the cursor as an opaque value and return it unchanged according to the API contract.

## Solved coding challenge: Fetch all cursor pages

**Challenge:** Write language-neutral pseudocode to read each page of an order collection until there is no next cursor. Keep the page size at 50.

**Solution:**

```text
cursor = absent
allOrders = empty list

repeat:
    request = GET /orders with limit=50
    if cursor exists:
        add cursor to request

    response = send request
    if response is not successful:
        handle the error and stop

    append response.items to allOrders
    cursor = response.nextCursor
until cursor is absent
```

The client should respect rate limits, avoid infinite loops if a server repeats the same cursor, and not assume a total count is available.

## Chapter checkpoint

- Pagination keeps large collection responses manageable.
- Offset pagination is simple but can shift when data changes and can be costly at large offsets.
- Cursor pagination uses an opaque continuation value and needs a stable order.
- Cap page sizes and define whether totals and next-page indicators are available.
- Next, add filtering, sorting, and search to collection requests.

## References

- [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/)
