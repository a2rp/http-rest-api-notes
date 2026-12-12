# Chapter 026 - Map CRUD Operations to HTTP

## Goal

CRUD means Create, Read, Update, and Delete. These common data operations map naturally to HTTP methods and resource paths. This chapter shows the mapping, explains where APIs differ, and practices with a small collection.

## CRUD in an API

Assume an API manages task resources:

```text
Collection: /v1/tasks
One task:   /v1/tasks/31
```

A common mapping is:

| CRUD action | Method and target | Common intent |
| --- | --- | --- |
| Create | `POST /v1/tasks` | Submit a new task for creation |
| Read collection | `GET /v1/tasks` | Retrieve tasks, often with filters or pagination |
| Read one | `GET /v1/tasks/31` | Retrieve one task |
| Replace | `PUT /v1/tasks/31` | Replace the representation at a known target |
| Partial update | `PATCH /v1/tasks/31` | Modify selected fields |
| Delete | `DELETE /v1/tasks/31` | Request removal of a task |

This is a common pattern, not a substitute for the actual API contract.

## Create

A client can submit the new task fields to the collection:

```http
POST /v1/tasks HTTP/1.1
Content-Type: application/json
Accept: application/json

{"title":"Prepare report","done":false}
```

The server validates and creates the resource. A successful response commonly uses `201 Created` and includes the new identifier or a `Location` header.

## Read

Read the collection:

```http
GET /v1/tasks?status=open&limit=20 HTTP/1.1
Accept: application/json
```

Read one task:

```http
GET /v1/tasks/31 HTTP/1.1
Accept: application/json
```

The server should return only data the caller is allowed to see. Collection responses should define how filters, pagination, and ordering work.

## Update

Replace a complete representation with `PUT` when the contract says the supplied data is the new representation:

```http
PUT /v1/tasks/31 HTTP/1.1
Content-Type: application/json

{"title":"Prepare annual report","done":false}
```

Change only selected fields with `PATCH` when the contract defines partial-update semantics:

```http
PATCH /v1/tasks/31 HTTP/1.1
Content-Type: application/json

{"done":true}
```

The server should reject unauthorized fields and validate all accepted values. A partial update must clearly define what omitted fields and null values mean.

## Delete

Request removal of one task:

```http
DELETE /v1/tasks/31 HTTP/1.1
```

The API may return `204 No Content` or another documented success response. A client should not expect a body when the status indicates no content.

## CRUD is not the whole application

Many domain operations are not simple CRUD. Examples include approving an application, reserving a limited seat, or initiating a payment. These actions may involve state transitions, authorization, concurrency, and external systems. Design a clear contract rather than forcing a misleading generic update.

## Permissions differ by operation

Being allowed to read a task does not mean a caller can edit or delete it. Define permissions per operation and resource. The server should verify them on every request, even if the client hides controls from unauthorized users.

## Solved exercises

### Exercise 1: Create a task

Which method and target commonly create a task when the server assigns its identifier?

**Solution:** `POST /v1/tasks` commonly creates an item under a collection.

### Exercise 2: Change one field

Which method commonly changes only the `done` field of task 31?

**Solution:** `PATCH /v1/tasks/31`, if the API contract defines partial updates that way.

### Exercise 3: Read is not edit permission

A user can retrieve a record. Does that automatically mean they can delete it?

**Solution:** No. Authorization should be checked for the requested method and resource. Read, update, and delete permissions can differ.

## Solved coding challenge: Design CRUD for a playlist

**Challenge:** Create a method and path set to list playlists, read playlist 12, create a playlist, change its name, and request its removal.

**Solution:**

```text
GET    /v1/playlists       list playlists
GET    /v1/playlists/12    read playlist 12
POST   /v1/playlists       create a playlist
PATCH  /v1/playlists/12    change the playlist name
DELETE /v1/playlists/12   request removal
```

The create and update bodies should follow documented schemas. The server should verify access and return the appropriate status for each operation.

## Chapter checkpoint

- CRUD is a useful starting point for mapping operations to HTTP.
- Use collection targets for listing and commonly for creation.
- Use item targets for reading, updating, and deleting one resource.
- `PUT` commonly replaces, while `PATCH` commonly changes selected fields.
- Define permissions and validation for every operation.
- Next, model resource relationships and nested paths.

## References

- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines/blob/vNext/Guidelines.md)
