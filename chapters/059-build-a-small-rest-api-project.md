# Chapter 059 - Build a Small REST API Project

## Project goal

Build a small private Notes API. An authenticated user can create, list, read, update, and delete their own notes. The project uses the concepts from earlier chapters: resources, HTTP methods, JSON, status codes, validation, authorization, pagination, errors, testing, and observability.

The examples are language-neutral so they can be implemented in any server framework.

## Define the resource

A note has:

```json
{
  "id": "note_71",
  "title": "Review HTTP methods",
  "body": "Compare safe and idempotent behavior.",
  "createdAt": "2026-12-08T10:30:00Z",
  "updatedAt": "2026-12-08T10:30:00Z"
}
```

The user ID is stored internally as the owner but is not accepted from the request body. The server gets the caller identity from validated authentication and uses it for every ownership check.

## Plan the endpoints

| Method and path | Purpose | Typical success |
| --- | --- | --- |
| `POST /notes` | Create a note for the caller | `201 Created` |
| `GET /notes` | List the caller's notes | `200 OK` |
| `GET /notes/{noteId}` | Read one owned note | `200 OK` |
| `PATCH /notes/{noteId}` | Change allowed fields | `200 OK` |
| `DELETE /notes/{noteId}` | Delete one owned note | `204 No Content` |

Each endpoint requires authentication. The service uses the authenticated user's ID to scope all database queries. A client must not be able to choose an owner by adding `ownerId` to JSON.

## Define request and response behavior

### Create a note

Request:

```http
POST /notes HTTP/1.1
Content-Type: application/json
Authorization: Bearer <development-token>

{"title":"Review HTTP methods","body":"Compare safe and idempotent behavior."}
```

Response:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"id":"note_71","title":"Review HTTP methods","body":"Compare safe and idempotent behavior.","createdAt":"2026-12-08T10:30:00Z","updatedAt":"2026-12-08T10:30:00Z"}
```

Validate that `title` is present, non-empty, and within a documented maximum length. `body` can be optional with a documented maximum size. Ignore or reject unknown fields according to a consistent policy. Do not store or return `ownerId` from untrusted input.

### List notes with pagination

Request:

```text
GET /notes?limit=20&after=<cursor>
```

Response:

```json
{
  "items": [
    {"id": "note_71", "title": "Review HTTP methods", "body": "Compare safe and idempotent behavior."}
  ],
  "nextCursor": null
}
```

Apply the owner filter before pagination. Set a default limit and enforce a maximum. Use a stable ordering, such as creation time plus ID as a tie-breaker. Treat the cursor as opaque and validate it before use.

### Read one note

Request:

```text
GET /notes/note_71
```

Return `200` with the note only when it belongs to the authenticated caller. Return the documented not-found response for an unknown or inaccessible ID. Some APIs choose the same response for both cases to avoid revealing whether another user's note exists.

### Update a note

Request:

```http
PATCH /notes/note_71 HTTP/1.1
Content-Type: application/json

{"title":"Review HTTP semantics"}
```

Only allow documented fields such as `title` and `body`. Do not let a caller change the note ID, owner, or server-maintained timestamps. Validate the new values and update `updatedAt` on the server.

### Delete a note

Request:

```text
DELETE /notes/note_71
```

If deletion succeeds and the API has no response body, return `204 No Content`. Repeating the request should not restore or modify a different note. Document how a repeated delete is reported, for example `204` again or `404` after removal.

## Use a consistent error shape

Example validation error:

```json
{
  "error": {
    "code": "validation_failed",
    "message": "The note could not be saved",
    "details": [{"field": "title", "code": "required"}]
  }
}
```

Example not-found error:

```json
{
  "error": {
    "code": "note_not_found",
    "message": "The requested note was not found"
  }
}
```

Use a stable error code for client logic. Keep messages safe and never include stack traces, database queries, credentials, or private notes belonging to another user.

## Application flow

Every request follows a similar sequence:

1. Parse the HTTP request and enforce body and header size limits.
2. Authenticate the caller.
3. Match the method and route.
4. Validate path parameters, query parameters, and body shape.
5. Apply authorization by scoping the data operation to the caller's user ID.
6. Perform the database operation using parameterized queries or a safe data access layer.
7. Convert the result into the documented response representation.
8. Record a safe request ID, route, status, and duration without logging note bodies or tokens.

## Solved implementation outline

```text
function createNote(request, caller):
    requireAuthenticated(caller)
    body = parseJson(request.body)
    validateAllowedKeys(body, ["title", "body"])
    validateTitle(body.title, required=true, maxLength=120)
    validateOptionalText(body.body, maxLength=10000)

    now = currentUtcTime()
    note = database.insert({
        ownerId: caller.id,
        title: trim(body.title),
        body: body.body or "",
        createdAt: now,
        updatedAt: now
    })
    return response(201, publicNote(note))

function listNotes(request, caller):
    requireAuthenticated(caller)
    limit = clamp(parseInteger(request.query.limit, default=20), 1, 100)
    cursor = validateCursor(request.query.after)
    page = database.findNotes(
        ownerId=caller.id,
        after=cursor,
        orderBy=["createdAt", "id"],
        limit=limit + 1
    )
    return response(200, makePage(page, limit))

function getNote(noteId, caller):
    requireAuthenticated(caller)
    note = database.findNote(id=noteId, ownerId=caller.id)
    if note is missing:
        return errorResponse(404, "note_not_found")
    return response(200, publicNote(note))

function patchNote(noteId, request, caller):
    requireAuthenticated(caller)
    body = parseJson(request.body)
    validateAllowedKeys(body, ["title", "body"])
    validateChangedFields(body)
    updated = database.updateOwnedNote(
        id=noteId,
        ownerId=caller.id,
        fields=body,
        updatedAt=currentUtcTime()
    )
    if updated is missing:
        return errorResponse(404, "note_not_found")
    return response(200, publicNote(updated))

function deleteNote(noteId, caller):
    requireAuthenticated(caller)
    deleted = database.deleteOwnedNote(id=noteId, ownerId=caller.id)
    if deleted is false:
        return errorResponse(404, "note_not_found")
    return response(204, noBody)
```

`publicNote` deliberately leaves out the internal owner ID. Each data operation includes `ownerId=caller.id`, which is essential for object-level authorization. Validate details in the chosen language and database layer, and use parameterized data operations rather than building queries by concatenating input strings.

## Test plan

Create automated tests for:

- Creating a note with a valid title.
- Rejecting missing, blank, overly long, or wrong-type fields.
- Listing only the authenticated user's notes.
- Enforcing default and maximum page sizes.
- Reading an owned note and hiding another user's note.
- Updating only permitted fields and preserving ownership.
- Deleting an owned note and leaving another user's note unchanged.
- Missing, invalid, and expired credentials.
- Database or storage failure behavior.
- Response shapes, content types, and status codes.

Use an isolated test database and fake credentials. Verify side effects as well as responses. Tests should not depend on execution order.

## Manual practice commands

With a development API running and a short-lived test token available in the environment:

```sh
curl --request POST \
  --header "Authorization: Bearer $API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{"title":"First note","body":"Created in a test environment."}' \
  "$API_BASE/notes"
```

Then list, read, patch, and delete the returned ID. Use only data you are allowed to modify. Do not put a real token into a committed file or share a verbose trace containing it.

## Exercises with solutions

### Exercise 1: Prevent owner spoofing

**Question:** The request body contains `{"title":"Private","ownerId":"user-b"}` while the caller is user A. Which owner should the server store?

**Solution:** The server should derive the owner from the authenticated caller and store user A. It should reject or ignore `ownerId` according to the documented unknown-field policy, never trust it as authority.

### Exercise 2: List a user's notes

**Question:** Should the database fetch all notes and then filter them in application memory?

**Solution:** No. Apply the caller's owner filter in the data query before pagination. This prevents leaking other users' data and avoids loading unnecessary records.

### Exercise 3: Choose create status

**Question:** A note is created and its representation is returned. Which status is a common choice?

**Solution:** `201 Created` is a common choice because a new resource was created.

### Exercise 4: Enforce a page limit

**Question:** A caller requests `limit=1000000`. What should the server do?

**Solution:** Validate and cap the requested size at the documented maximum, or reject the value consistently. Do not execute an unbounded query.

### Exercise 5: Verify object authorization

**Question:** User A changes a note ID in the path to one owned by user B. What must happen?

**Solution:** The data lookup or update must be scoped to user A. The server returns its documented denial or not-found result and must not reveal or change user B's note.

## Coding challenge: Add optimistic concurrency

Extend note updates to prevent silently overwriting a newer version. Assume each note has a `version` integer. A client includes the version it read. The update succeeds only if that version is still current.

### Solved challenge

```text
function patchNote(noteId, request, caller):
    body = parseJson(request.body)
    expectedVersion = requireInteger(request.header["If-Note-Version"])
    changes = validateAllowedNoteChanges(body)

    updated = database.updateWhere(
        id=noteId,
        ownerId=caller.id,
        version=expectedVersion,
        set=changes,
        increment={"version": 1},
        setValues={"updatedAt": currentUtcTime()}
    )

    if updated is missing:
        if database.ownedNoteExists(noteId, caller.id):
            return errorResponse(409, "note_version_conflict")
        return errorResponse(404, "note_not_found")

    return response(200, publicNote(updated))
```

The version comparison and update must happen atomically in the database. The client can reload the latest note and decide whether to reapply its change. Do not include another user's note details in conflict responses.

## Key takeaways

- Design endpoints around the note resource and use HTTP methods consistently.
- Derive ownership from authenticated identity, never from client-supplied owner fields.
- Scope every list, read, update, and delete operation by owner.
- Validate inputs, bound pagination, use stable errors, and test side effects.
- Protect credentials and private note content in commands, logs, and test fixtures.
- Use concurrency checks when overwriting newer data would be harmful.

## References

- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines/blob/vNext/Guidelines.md)
