# Chapter 024 - Model API Resources

## Goal

Resource modeling turns the concepts of an application into stable API entities. Good resource boundaries make routes understandable and help teams choose fields, identifiers, and relationships consistently.

## Start with the domain

Before designing paths, list the important concepts the application manages. For a simple library, these might be:

```text
Book
Author
Member
Loan
```

Ask what each concept represents, which fields describe it, and how long it exists. A resource should represent a meaningful item or collection in the domain, not necessarily a database table.

## Resource identifiers

Each individual resource needs a way to identify it within the API. Examples:

```text
/books/42
/members/815
/loans/2026-0091
```

Identifiers can be numbers, strings, or opaque tokens. Clients should treat identifiers as values supplied by the API. They should not infer private information or predictable sequence rules unless the contract promises them.

An identifier should remain stable enough for clients to refer to a resource. Changing identifiers can break saved links, caches, and integrations.

## Collections and individual resources

A collection route identifies a group:

```text
/books
```

An item route identifies one member of that group:

```text
/books/42
```

The HTTP method distinguishes the requested operation. `GET /books` can retrieve a collection, while `POST /books` can create a new book if the API defines that behavior.

## Fields and representations

A representation exposes fields that clients need. It should not blindly mirror every database column. For example:

```json
{
  "id": 42,
  "title": "The Quiet Forest",
  "authorId": 8,
  "available": true
}
```

The representation includes useful public information. It omits internal details such as private storage keys, password hashes, or operational flags. The server must decide which fields may be read or modified by each client.

## Model relationships

Resources often relate to other resources. A book can have an author, and a member can have loans. Relationships can be represented with identifiers or links:

```json
{
  "id": 42,
  "title": "The Quiet Forest",
  "authorId": 8
}
```

Or the response may include a related link:

```json
{
  "id": 42,
  "title": "The Quiet Forest",
  "links": {
    "author": "/authors/8"
  }
}
```

Choose a design that works for the expected clients and document how related resources are fetched. Avoid deeply nested responses that are difficult to paginate or update.

## Singular versus plural naming

Collection paths commonly use plural nouns such as `/books` and `/members`. Consistency is more important than the exact convention. If one collection uses plural nouns, use the same pattern throughout the API.

Use clear resource names. Avoid unclear abbreviations and inconsistent spellings. A path should be understandable to a new client developer without guessing private implementation details.

## Resource versus action

Resources are usually nouns, while methods communicate standard operations:

```text
POST /books       create a book
DELETE /books/42  request removal of a book
```

Some business operations are not simple CRUD changes, such as approving a loan or initiating a shipment. Represent these operations with a clear contract. Do not force them into a misleading field update just to avoid an action concept.

## Avoid leaking implementation details

An API route should express the public domain, not expose table names or internal service names. Internal storage can be reorganized without changing the public contract when the API model is independent from it.

Resource modeling also helps authorization. The server can evaluate who owns a resource and whether the requested operation is allowed. An opaque identifier alone is not authorization.

## Solved exercises

### Exercise 1: Identify a collection and item

Which path is the collection, and which path identifies one book: `/books` or `/books/42`?

**Solution:** `/books` is the collection. `/books/42` identifies one book.

### Exercise 2: Should a password hash be a public field?

Should a user representation include the internal password hash because it exists in the database?

**Solution:** No. Representations should include only fields clients need and are permitted to see. A password hash is sensitive internal data.

### Exercise 3: Is an ID permission?

If a client guesses `/members/815`, does possession of the identifier grant access?

**Solution:** No. The server must authenticate the caller and check authorization for the resource. Identifiers locate resources, but they do not grant permission.

## Solved coding challenge: Model a course catalog

**Challenge:** Design collection and item paths for courses and lessons, then show a course representation that refers to an instructor without exposing internal database details.

**Solution:**

```text
/courses
/courses/7
/courses/7/lessons
/courses/7/lessons/3
```

Example representation:

```json
{
  "id": 7,
  "title": "Introductory Drawing",
  "instructorId": 18,
  "active": true
}
```

The API contract should explain whether lessons are independently addressable, how the instructor is retrieved, and which fields each caller may see or change.

## Chapter checkpoint

- Model resources from domain concepts, not just database tables.
- Collections and individual resources usually have related path patterns.
- Representations should expose useful fields and protect internal or sensitive data.
- Resource identifiers locate data but do not grant authorization.
- Use consistent names and document relationships.
- Next, design clear endpoint paths.

## References

- [Fielding: REST Architectural Style](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm)
