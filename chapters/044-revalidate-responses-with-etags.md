# Chapter 044 - Revalidate Responses with ETags

## Goal

An entity tag, or ETag, is a validator for a representation. Clients can use validators to avoid downloading unchanged data and to prevent updates based on stale versions. This chapter introduces `ETag`, `If-None-Match`, `If-Match`, and their response patterns.

## What is an ETag?

An ETag is an opaque value assigned by a server to a particular representation version:

```http
ETag: "book-42-v7"
```

Clients should treat it as an opaque string. They should not construct or interpret its internal format. The server may generate a value from a version counter, content hash, or another method.

## Conditional read with If-None-Match

The client first requests a resource:

```http
GET /v1/books/42 HTTP/1.1
Host: library.example.test
```

The server returns the representation and an ETag:

```http
HTTP/1.1 200 OK
ETag: "book-42-v7"
Content-Type: application/json

{"id":42,"title":"The Quiet Forest"}
```

Later, the client asks whether that version is still current:

```http
GET /v1/books/42 HTTP/1.1
Host: library.example.test
If-None-Match: "book-42-v7"
```

If the representation has not changed, the server can respond:

```http
HTTP/1.1 304 Not Modified
ETag: "book-42-v7"
```

The client can reuse its stored representation according to the cache rules. If it changed, the server returns a new representation and validator.

## Conditional update with If-Match

A client can protect an update from overwriting a newer representation by sending the ETag it previously received:

```http
PATCH /v1/books/42 HTTP/1.1
Host: library.example.test
If-Match: "book-42-v7"
Content-Type: application/json

{"title":"The Quiet Forest, Revised Edition"}
```

If the current version still matches, the server applies the update. If another client changed the resource first, the server can reject the stale update with `412 Precondition Failed`.

This pattern is a form of optimistic concurrency control. It prevents a client from silently overwriting an unexpected newer version.

## Strong and weak validators

A strong ETag indicates byte-for-byte equivalence of the selected representation under the protocol's comparison rules. A weak ETag begins with `W/` and indicates semantic equivalence for cases where byte-level identity is not required:

```http
ETag: W/"catalog-v3"
```

Conditional headers have comparison rules. Use the validator exactly as issued and let the server and HTTP library apply those rules. Do not remove the `W/` marker or compare tags manually unless the application has a defined reason.

## ETags are not secrets or permissions

An ETag helps validate a representation version. It is not an authentication credential and does not prove that a caller may access the resource. Authorization still applies to conditional requests.

An ETag should not expose private data. Treat it as metadata that may be logged and returned to clients.

## Last-Modified validators

An API may also use modification timestamps with `Last-Modified` and conditional time headers. Timestamp precision and clock differences can make these validators less exact than entity tags. Some APIs use both. Follow the endpoint contract.

## When to use conditional requests

- Revalidate cached data without transferring an unchanged body.
- Prevent overwriting a resource changed by another client.
- Reduce bandwidth for large representations.
- Detect edits made after a user loaded a form.

Conditional requests are useful only when the server generates and checks validators consistently. All update paths should maintain the resource version correctly.

## Solved exercises

### Exercise 1: Reuse unchanged data

A client has ETag `"v4"` and sends `If-None-Match: "v4"`. The server returns `304`. Should the client expect a new representation body?

**Solution:** No. The client can reuse the stored representation according to cache rules.

### Exercise 2: Reject a stale update

A client sends `If-Match: "v4"`, but the server's current ETag is `"v5"`. What should the server do?

**Solution:** It should not apply the stale update. It can return `412 Precondition Failed` so the client can fetch the current representation and resolve the conflict.

### Exercise 3: Is an ETag authorization?

Does knowing a resource's ETag grant permission to read or update it?

**Solution:** No. An ETag is a validator, not a credential. The server must still check authorization.

## Solved coding challenge: Prevent a lost update

**Challenge:** A client reads a profile with ETag `"profile-v12"` and wants to change its display name only if no one has changed the profile since. Write a conditional update request and describe the conflict result.

**Solution:**

```http
PATCH /v1/profiles/204 HTTP/1.1
Host: accounts.example.test
If-Match: "profile-v12"
Content-Type: application/json

{"displayName":"Mira Sen"}
```

If the current representation still has that validator, the server can apply the update. If it has changed, the server returns `412 Precondition Failed`, and the client should fetch the current profile before deciding how to proceed.

## Chapter checkpoint

- ETags are opaque validators for representations.
- `If-None-Match` can avoid sending an unchanged response body.
- `If-Match` can prevent overwriting a newer resource version.
- `304` and `412` represent different conditional outcomes.
- ETags do not grant access; authentication and authorization still apply.
- Next, learn response compression.

## References

- [MDN: ETag header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/ETag)
