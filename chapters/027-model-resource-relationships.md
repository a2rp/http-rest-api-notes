# Chapter 027 - Model Resource Relationships

## Goal

Resources are connected. A course can have lessons, an order can have line items, and an author can have books. This chapter explains common ways to represent relationships without making paths or response bodies confusing.

## Identify the relationship

Start by describing the domain relationship in plain language:

```text
One course contains many lessons.
One lesson belongs to one course.
One author can write many books.
```

This helps decide whether a related item is a child resource, an independent resource, or simply a field in a representation.

## Nested collection paths

A nested path can express a relationship:

```text
/v1/courses/7/lessons
/v1/courses/7/lessons/3
```

These paths can mean the lesson collection for course 7 and lesson 3 within that course. Nested paths are helpful when the parent context matters, such as when lesson identifiers are only unique within a course.

If lesson 3 has a globally stable identifier and can be accessed independently, an API may also expose:

```text
/v1/lessons/3
```

Do not create several equivalent routes without a clear need. Duplicated routes can complicate authorization, caching, and documentation.

## Foreign identifiers in representations

A representation can include the identifier of a related resource:

```json
{
  "id": 7,
  "title": "Introductory Drawing",
  "instructorId": 18
}
```

This keeps the response compact. The client can make a separate request for instructor 18 if it needs that resource.

## Embed related data

An API may include a related representation inline:

```json
{
  "id": 7,
  "title": "Introductory Drawing",
  "instructor": {
    "id": 18,
    "name": "Ravi Das"
  }
}
```

Embedding can reduce additional requests, but it can make responses large or stale. The API should document whether the embedded data is a full resource, a selected summary, or a snapshot.

Some APIs allow optional embedding with a query parameter:

```text
/v1/courses/7?include=instructor
```

The parameter name and allowed relationships are API-specific.

## Links between resources

A representation can include links that tell a client where related resources are available:

```json
{
  "id": 7,
  "title": "Introductory Drawing",
  "links": {
    "self": "/v1/courses/7",
    "lessons": "/v1/courses/7/lessons"
  }
}
```

Clients should follow links according to the API contract rather than assuming that identifiers can always be transformed into paths. Hypermedia links are especially useful when the server wants to guide available transitions.

## Relationship authorization

Authorization can depend on both the parent and child. When a request targets `/courses/7/lessons/3`, the server should verify that lesson 3 belongs to course 7 if the path claims that relationship. It should also verify that the caller may read or change the relevant resources.

Never assume a nested path is authorized merely because the identifier appears under a parent. Validate relationships on the server to prevent access to the wrong resource.

## Avoid unbounded embedding

Embedding an author, all books by that author, all reviews per book, and every reviewer can create a very large nested response. Prefer a small summary, a link, or a paginated related collection. Keep response size and request count in balance.

## Solved exercises

### Exercise 1: Choose a nested route

What path could retrieve lesson 3 belonging to course 7?

**Solution:** `/v1/courses/7/lessons/3` is one clear nested path, assuming the API defines that relationship.

### Exercise 2: Should all related data be embedded?

A course has thousands of lessons. Should the course response include every lesson body by default?

**Solution:** Usually not. The response could become very large. Return a course summary and provide a paginated lessons collection or a link.

### Exercise 3: Validate parent-child association

A request targets `/courses/7/lessons/3`, but lesson 3 belongs to course 8. What should the server do?

**Solution:** It should not return or change lesson 3 as if it belonged to course 7. It should validate the association and return the documented error or not-found response.

## Solved coding challenge: Design a course relationship

**Challenge:** Show a response for course 7 with an instructor identifier and a link to its lessons. Avoid embedding the full lesson list.

**Solution:**

```json
{
  "id": 7,
  "title": "Introductory Drawing",
  "instructorId": 18,
  "links": {
    "self": "/v1/courses/7",
    "lessons": "/v1/courses/7/lessons"
  }
}
```

The related lesson collection can be fetched separately and paginated. The API must define whether the paths are relative or absolute and what authorization applies.

## Chapter checkpoint

- Relationships should reflect the domain, not merely database joins.
- Nested routes can express parent context but should not become excessively deep.
- Related data can be represented by identifiers, embedded summaries, or links.
- Avoid unbounded embedding and paginate large related collections.
- Validate parent-child relationships and permissions on the server.
- Next, plan API versioning.

## References

- [Zalando RESTful API Guidelines](https://opensource.zalando.com/restful-api-guidelines/)
