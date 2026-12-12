# Chapter 017 - Create Resources with POST

## Goal

`POST` submits a representation or instruction for the server to process. A common REST pattern uses `POST` on a collection to create a new resource. This chapter explains the request, validation, success response, duplicate risk, and safe client behavior.

## Create under a collection

Suppose a service manages reading notes. A client can submit a new note to the collection:

```http
POST /v1/notes HTTP/1.1
Host: notes.example.test
Content-Type: application/json
Accept: application/json

{"title":"Review API design","body":"Compare two endpoint patterns."}
```

The collection path is `/v1/notes`. The request body provides initial fields. The server decides whether the input is valid, whether the caller is allowed to create a note, and how the new resource is stored.

## Created response

If the server creates the resource, it commonly returns status `201 Created`. The response can include the resource and a `Location` header:

```http
HTTP/1.1 201 Created
Location: /v1/notes/73
Content-Type: application/json

{"id":73,"title":"Review API design","body":"Compare two endpoint patterns."}
```

The status tells the client that creation succeeded. The identifier and location allow later requests to refer to the created note. APIs may choose another valid response shape, which should be documented.

## Server-side validation

The server should validate:

- The request body can be parsed using the declared media type.
- Required fields are present.
- Field values have allowed types and lengths.
- Values satisfy business rules.
- The caller is authenticated and authorized when required.
- The request does not violate quotas or ownership rules.

Client-side checks can help people correct a form quickly, but they cannot replace server validation. A client can be changed or bypassed.

## POST can do more than create

`POST` is not limited to creating resources. It can ask a server to process submitted data, start a task, or perform an operation that does not fit a simple resource update. The API should make the target and contract clear.

For a collection, `POST /notes` commonly means create a note. For a custom processing operation, choose a clear, documented route and explain whether it is safe to repeat.

## Repeating a POST can create duplicates

`POST` is not generally idempotent. If a client sends a create request and then loses its connection before receiving a response, it may not know whether creation succeeded. Sending the same request again could create a duplicate.

Do not blindly retry a creation request after an uncertain outcome. Depending on the API, safer options include checking the collection, using a documented idempotency key, or asking the user to verify. A later chapter explains idempotency keys.

## Error responses

The server can reject a `POST` request for several reasons:

- Missing or invalid fields.
- Unsupported content type.
- Missing authentication or insufficient permission.
- A conflict with an existing resource or business rule.
- A request that is too large.
- Temporary service failure.

The API contract should define statuses and a consistent error body. The client should preserve user input where appropriate and explain how to correct the problem without exposing internal details.

## POST and caching

Do not assume a `POST` response behaves like a cached `GET`. Caching behavior depends on HTTP semantics and response directives. For create operations, the client should normally use the response returned by the server and follow any location or validator information it provides.

## Example with a form

A web form might collect a task title and priority. The client serializes the values according to the API contract:

```json
{
  "title": "Prepare the agenda",
  "priority": 2
}
```

If the contract requires an integer from 1 to 3, the server should reject values outside that range. A JSON parser only verifies JSON syntax, not the domain rule.

## Solved exercises

### Exercise 1: Choose the collection target

A client wants to create a new review. Which target is a common collection-oriented choice: `POST /reviews` or `POST /reviews/42`?

**Solution:** `POST /reviews` is the common collection-oriented choice when the server assigns the new review's identifier. The API contract defines the exact route.

### Exercise 2: Interpret a created response

A server returns `201 Created` and `Location: /notes/73`. What can the client infer?

**Solution:** The server reports that it created a resource. The location identifies where the client can address that resource, subject to the API contract.

### Exercise 3: Retry after a timeout

A client times out after sending `POST /orders`. Is it always safe to send the same request again?

**Solution:** No. The first request may have succeeded even though its response was lost. A second `POST` may create a duplicate. The client should use a documented retry or idempotency strategy.

## Solved coding challenge: Create a profile

**Challenge:** Write a request to create a profile with display name `Mira` and language `en`. Show a possible successful response with an identifier.

**Solution:**

```http
POST /v1/profiles HTTP/1.1
Host: accounts.example.test
Content-Type: application/json
Accept: application/json

{"displayName":"Mira","language":"en"}
```

Possible response:

```http
HTTP/1.1 201 Created
Location: /v1/profiles/204
Content-Type: application/json

{"id":204,"displayName":"Mira","language":"en"}
```

The service must still authenticate and authorize the caller if required, validate the fields, and document how duplicate submissions are handled.

## Chapter checkpoint

- `POST` submits data for processing and commonly creates under a collection.
- The server validates fields and permissions before creating a resource.
- `201 Created` can be paired with a `Location` header.
- Repeating `POST` may duplicate an operation, so handle uncertain outcomes carefully.
- Next, compare full replacement with partial updates.

## References

- [RFC 9110: POST](https://www.rfc-editor.org/rfc/rfc9110#name-post)
