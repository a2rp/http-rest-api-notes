# Chapter 051 - Upload and Download Files Safely

## What you will learn

APIs often need to accept documents, images, or data exports and return files to clients. File transfer needs extra care because files can be large, malformed, private, or intentionally crafted to exploit unsafe handling.

This chapter explains common HTTP patterns for uploads and downloads, how multipart form data works, why streaming matters, and how to handle files safely.

## Uploading a file with multipart form data

An HTML form or API client can send a file using `multipart/form-data`. The request body contains separate parts divided by a boundary. A part can include a text field, a file name, a media type, and the file bytes.

Conceptual request:

```http
POST /api/documents HTTP/1.1
Authorization: Bearer <access-token>
Content-Type: multipart/form-data; boundary=----Boundary42

------Boundary42
Content-Disposition: form-data; name="category"

invoice
------Boundary42
Content-Disposition: form-data; name="file"; filename="invoice.pdf"
Content-Type: application/pdf

<file bytes>
------Boundary42--
```

The boundary separates the parts. Clients should generate a valid boundary and matching content type. When using a browser's form-data helper, let the client library set the boundary header. Manually writing a generic multipart content type without the matching boundary can make the body impossible to parse.

## Other upload approaches

- **Raw body:** Send the file bytes directly when the request contains only one file and metadata is not needed.
- **Multipart form:** Send files alongside text fields or multiple files in one request.
- **Direct object-storage upload:** The API authorizes a short-lived upload destination, and the client uploads bytes directly to storage. The API then verifies the completed object before using it.
- **Resumable upload:** Split a large file into chunks and track upload state so a failed connection does not require starting over.

Choose the simplest flow that meets file size, reliability, and security needs. Short-lived upload permissions should be restricted to one object and limited in time and size.

## Validate before trusting a file

The file name and `Content-Type` supplied by the client are claims, not proof. A safe upload pipeline can:

1. Require authentication and authorization for the destination record.
2. Enforce request, part-count, and individual file-size limits.
3. Allow only necessary file types for the feature.
4. Check the actual file signature or parse the expected format where practical.
5. Generate a storage name instead of using the supplied path or name as a filesystem path.
6. Store the file outside executable application directories or in separate object storage.
7. Scan or quarantine files when the product's threat model requires it.
8. Record ownership, size, detected media type, checksum, and upload state.

Avoid trusting the extension alone. A file named `picture.png` may contain unrelated or harmful content. Never construct a storage path directly from an untrusted filename; names can contain traversal sequences or platform-specific path characters.

## Stream large files

Loading a complete large file into memory can exhaust the server. Streaming processes or transfers smaller pieces over time.

```text
incoming request stream -> size counter -> validator -> temporary storage
```

Enforce a size limit while reading, not only from a declared `Content-Length`, because the header may be absent or untrustworthy. Stop reading when the limit is exceeded, clean up partial data, and return a clear client error.

For downloads, stream from storage to the response while handling client disconnects and storage errors. Avoid buffering many large downloads in memory.

## Downloading files

A download endpoint may return a response like this:

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: attachment; filename="report.pdf"
Content-Length: 42810

<file bytes>
```

`Content-Type` describes the representation. `Content-Disposition: attachment` usually asks the browser to save it. Set a safe filename and avoid reflecting untrusted input without proper encoding. For content that should display in the browser, choose the intended disposition and still consider a restrictive content policy.

### Range requests

For large media or resumable downloads, a client may request a byte range. A server that supports ranges can return `206 Partial Content` with headers describing the returned portion. If ranges are not supported or the range is invalid, the server should follow a consistent documented behavior. Do not claim range support unless the implementation correctly maps requested bytes to the stored representation.

## Authorization and private files

A hard-to-guess file ID is not a permission check. Before returning a private file, verify the current caller is allowed to access the file's owner or related record. Avoid exposing storage keys or internal paths in responses.

For a short-lived signed download link, scope it to a single object, use a short expiration, avoid placing unrelated privileges in it, and consider whether it can be forwarded to another person. Revoke or rotate access when the associated account or file is removed.

## Error behavior

Use clear, consistent responses:

- `400 Bad Request` for malformed multipart structure or missing required fields.
- `401 Unauthorized` when authentication is missing or invalid.
- `403 Forbidden` when the caller is authenticated but lacks permission.
- `404 Not Found` when the file is unavailable, or when hiding its existence is part of the policy.
- `413 Content Too Large` when a configured request or file limit is exceeded.
- `415 Unsupported Media Type` when the file type is not accepted.
- `500` or `503` for server or storage failures, without leaking internal paths or credentials.

The exact response contract should match the API's conventions. Clean up incomplete temporary uploads after errors and timeouts.

## Common misconceptions

- **“The filename extension proves the file type.”** It does not. Validate the content and use a controlled storage name.
- **“A declared content length is always accurate.”** Enforce limits while reading the stream.
- **“Random file IDs make private downloads secure.”** Authorization is still required.
- **“Accepting files is safe if the application never executes them.”** Files can still consume storage, trigger parser vulnerabilities, or harm users who download them.
- **“Multipart boundary can be omitted.”** The body parser needs the boundary to identify parts.
- **“Buffering the whole upload is simpler and always fine.”** Large concurrent uploads can consume excessive memory.

## Exercises with solutions

### Exercise 1: Choose the request format

**Question:** A profile form sends one avatar and a short display name. Which request format is a reasonable choice?

**Solution:** `multipart/form-data` is a reasonable choice because it can carry both text fields and file bytes in separate parts.

### Exercise 2: Reject a large file

**Question:** A service permits files up to 8 MiB. The request declares a smaller size but the stream exceeds 8 MiB. What should the server do?

**Solution:** Stop accepting the stream, delete partial temporary data, and return a response indicating the content is too large, commonly `413 Content Too Large`. Enforce the limit based on bytes actually read.

### Exercise 3: Protect a download

**Question:** A caller knows a document's ID. Is that enough to download it?

**Solution:** No. The API must verify the caller is authorized to access the document. An unpredictable ID reduces guessing but does not replace access control.

### Exercise 4: Handle a misleading media type

**Question:** A client labels executable content as `image/png`. Should the server trust the header?

**Solution:** No. Treat it as an untrusted claim. Check the file signature or parse the expected format and enforce an allowlist appropriate to the feature.

### Exercise 5: Avoid memory exhaustion

**Question:** Many users may upload large videos at the same time. What implementation approach helps control memory use?

**Solution:** Stream each upload through size checks and validation to durable storage instead of loading the complete file into memory. A direct, short-lived object-storage upload may also fit the design.

## Coding challenge: Implement a safe upload outline

Write pseudocode for a private document upload. It must authenticate the user, enforce an 8 MiB limit while streaming, generate a storage key, and clean up a failed partial upload.

### Solved challenge

```text
function uploadDocument(request, user):
    if user is not authenticated:
        return response(401, {"error": "authentication_required"})

    if not userCanUploadDocuments(user):
        return response(403, {"error": "forbidden"})

    temporaryObject = createPrivateTemporaryObject()
    bytesReceived = 0

    try:
        for chunk in request.fileStream:
            bytesReceived = bytesReceived + size(chunk)
            if bytesReceived > 8 * 1024 * 1024:
                abortAndDelete(temporaryObject)
                return response(413, {"error": "file_too_large"})
            writeChunk(temporaryObject, chunk)

        if not contentMatchesAllowedDocumentType(temporaryObject):
            abortAndDelete(temporaryObject)
            return response(415, {"error": "unsupported_file_type"})

        key = generateRandomStorageKey()
        finalizePrivateObject(temporaryObject, key)
        saveFileRecord(owner=user.id, storageKey=key, size=bytesReceived)
        return response(201, {"fileId": createPublicFileId()})
    catch storageError:
        abortAndDelete(temporaryObject)
        return response(503, {"error": "upload_unavailable"})
```

Production code should also enforce an overall request limit, validate required metadata, handle client disconnects, prevent duplicate record creation, and ensure the object and database record cannot be left inconsistent. Keep storage keys private and authorize every later download.

## Key takeaways

- Use multipart requests when a request includes files and form fields.
- Validate actual bytes, enforce limits while streaming, and generate storage names.
- Treat file names, media types, and declared sizes as untrusted input.
- Authorize every private download and use safe response filenames.
- Clean up partial uploads and avoid buffering large files in memory.
- Document range behavior and temporary download access clearly.

## References

- [MDN: Sending and retrieving forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Sending_and_retrieving_form_data)
