# Chapter 009 - Build an HTTP Request

## Goal

An HTTP request tells a server what the client wants to do and supplies the context needed to do it. This chapter breaks down the method, target, headers, and optional body, then shows how to build requests that follow an API contract.

## The request parts

A request can contain:

1. A method that communicates the intended operation.
2. A request target, commonly a path and optional query string.
3. Headers that provide metadata.
4. An optional body containing input data.

Example:

```http
POST /v1/tasks?notify=false HTTP/1.1
Host: tasks.example.test
Content-Type: application/json
Accept: application/json

{"title":"Review chapter","done":false}
```

The method is `POST`. The target is `/v1/tasks?notify=false`. The headers describe the host and content formats. The JSON body contains data for the operation.

## Choose the method from the operation

The method should reflect the operation described by the API contract. Common methods include:

- `GET` to retrieve a representation.
- `POST` to submit data for processing or create a resource under a collection.
- `PUT` to replace a resource representation or create it at a known target when the API defines that behavior.
- `PATCH` to partially modify a resource.
- `DELETE` to request removal of a resource.

These methods have defined HTTP semantics. Do not pick one only because its name sounds convenient. Later chapters discuss each method and its retry behavior.

## Choose the target

The path identifies the route or resource. The query string can carry optional parameters such as filters or page limits.

```text
/v1/tasks/31
/v1/tasks?status=open&limit=20
```

The first target identifies one task. The second asks for a collection with filtering and limiting behavior defined by the API.

Avoid placing sensitive values in the target. URLs may be recorded in logs and histories. Use the API's authentication design for credentials.

## Add headers deliberately

Headers are not decorative. Include only those required by the protocol, client, or API contract. Common examples include:

- `Accept` to say which response media types the client can process.
- `Content-Type` to declare the format of a request body.
- `Authorization` to carry an authentication credential according to the API's rules.
- `If-Match` to make an update conditional on a known representation version.

For JSON input, a request commonly includes:

```http
Content-Type: application/json
Accept: application/json
```

`Content-Type` applies to the content being sent. `Accept` describes acceptable content in the response. They are easy to confuse, so check which direction each header describes.

## Include a body when the operation needs input

A request body can carry structured data such as a JSON object:

```json
{
  "title": "Prepare the meeting",
  "priority": 2
}
```

The body must follow the declared media type and the API's field rules. JSON property names, value types, and required fields should match the contract. A server should validate input even when a client has already validated it.

Do not assume every method uses a body. Some methods commonly do not, and some client or intermediary combinations handle unusual cases inconsistently. Follow the documented API behavior.

## Make a request with a command-line client

A command-line HTTP client can help you inspect requests during development. A conceptual example is:

```sh
curl -i \
  -H "Accept: application/json" \
  "http://localhost:8080/v1/tasks?status=open"
```

This sends a request to a local development service. The `-i` option asks the tool to display response headers with the body. For real applications, use a maintained HTTP library rather than shelling out to a command-line tool for every request.

To send JSON, a command can include the content type and body:

```sh
curl -i \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  --data '{"title":"Prepare the meeting"}' \
  "http://localhost:8080/v1/tasks"
```

Shell quoting differs between operating systems. In a Windows shell, quotes and escaping may need adjustment. Use only local services or systems you are authorized to test.

## Build requests from user input safely

If a user enters a search phrase, encode it as a query parameter using a URL builder provided by the language or HTTP library. If a user enters text for a JSON body, use a JSON serializer. Do not construct JSON or URLs by inserting raw user text into strings, because special characters can change the structure and cause bugs or security issues.

```text
User input -> URL parameter encoder -> request target
User data  -> JSON serializer       -> request body
```

## Solved exercises

### Exercise 1: Find each request component

In the request below, identify the method, target, content type, and body.

```http
POST /notes HTTP/1.1
Content-Type: application/json

{"title":"Weekend plan"}
```

**Solution:** The method is `POST`. The target is `/notes`. The content type is `application/json`. The body is `{"title":"Weekend plan"}`.

### Exercise 2: Distinguish two headers

What is the difference between `Content-Type` and `Accept`?

**Solution:** `Content-Type` describes the media type of the message body being sent. `Accept` describes response media types the client can process.

### Exercise 3: Choose a place for search text

For a read-only search for `blue chair`, should the search value usually be placed in the URL query or inside a JSON request body?

**Solution:** A read-only search commonly uses a query parameter, such as `?q=blue%20chair`, if the API contract defines that behavior. The client should encode the value with a URL builder.

## Solved coding challenge: Create a task request

**Challenge:** Write an HTTP request that creates a task with title `Pay rent`, asks for JSON in the response, and declares JSON as the request body format.

**Solution:**

```http
POST /v1/tasks HTTP/1.1
Host: tasks.example.test
Content-Type: application/json
Accept: application/json

{"title":"Pay rent"}
```

The API contract would define whether `title` is required, whether other fields are allowed, how authentication works, and what success or validation-error responses look like.

## Chapter checkpoint

- A request combines a method, target, headers, and optional body.
- Choose the method and target according to the API contract.
- `Content-Type` describes sent content, while `Accept` describes acceptable response content.
- Encode query values and serialize JSON with appropriate libraries.
- Keep credentials out of URLs and test only systems you are allowed to use.
- Next, examine HTTP responses.

## References

- [MDN: HTTP messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
