# Chapter 061 - Check Understanding with a Solved Quiz

## Instructions

Try each question before reading the answer. Choose the best answer based on the API behavior described. The explanations are part of the lesson, so review them even when you select the correct option.

## Question 1: HTTP request parts

Which item most directly tells a server what operation the client wants to perform?

A. HTTP method  
B. JSON property order  
C. Response body length  
D. Browser window size

**Answer: A.** The method, such as `GET`, `POST`, `PUT`, or `DELETE`, communicates the request's intended operation together with the target resource.

## Question 2: Retrieve a resource

Which method is the normal choice to retrieve a resource without changing it?

A. `PATCH`  
B. `GET`  
C. `DELETE`  
D. `CONNECT`

**Answer: B.** `GET` is intended to retrieve a representation. It should not trigger a hidden business change.

## Question 3: Resource created

A request successfully creates a new record and returns it. Which status is a common fit?

A. `201 Created`  
B. `301 Moved Permanently`  
C. `401 Unauthorized`  
D. `503 Service Unavailable`

**Answer: A.** `201` communicates that a new resource was created.

## Question 4: Authentication

Which status commonly signals that valid authentication is missing or invalid?

A. `401`  
B. `202`  
C. `204`  
D. `304`

**Answer: A.** `401 Unauthorized` indicates that the caller needs valid authentication. `403 Forbidden` commonly indicates an authenticated caller lacks permission.

## Question 5: Query parameter

In `/products?limit=10`, which part is the query parameter?

A. `/products`  
B. `limit=10`  
C. `GET`  
D. The response status

**Answer: B.** Query parameters follow the question mark in the request target. They commonly control filtering, sorting, or pagination.

## Question 6: JSON request content type

Which header describes a JSON request body?

A. `Content-Type: application/json`  
B. `Accept-Encoding: close`  
C. `Host: JSON`  
D. `Location: application/json`

**Answer: A.** `Content-Type` describes the media type of the body being sent.

## Question 7: Response preference

Which header commonly tells the server which response media type the client can process?

A. `Accept`  
B. `Content-Length`  
C. `If-Range`  
D. `Date`

**Answer: A.** `Accept` communicates a client's response representation preferences.

## Question 8: Authorization scope

A logged-in user changes a record ID and reads another user's private record. Which protection should prevent this?

A. Object-level authorization  
B. JSON indentation  
C. Browser cache clearing  
D. A random request ID

**Answer: A.** The server must check whether this caller may access this specific object. Knowing or guessing an ID is not permission.

## Question 9: CORS

What does CORS primarily control?

A. Whether browser scripts may access certain cross-origin responses  
B. Whether every client must authenticate  
C. Whether a database query is parameterized  
D. Whether HTTP uses compression

**Answer: A.** CORS is enforced by browsers and controls script access across origins. It does not replace API authentication or authorization.

## Question 10: Idempotency

Why might a create or payment endpoint accept an idempotency key?

A. To prevent a retry from repeating the same operation  
B. To encrypt the response body  
C. To change a `GET` into a `POST`  
D. To bypass user authorization

**Answer: A.** If a client times out and retries, an idempotency key lets the server recognize the same operation and return its saved outcome rather than applying it again.

## Question 11: Webhook duplicate

A webhook is delivered twice with the same event ID. What should a well-designed receiver do?

A. Apply the business effect twice  
B. Deduplicate and acknowledge the repeated event safely  
C. Disable all future events  
D. Return a stack trace

**Answer: B.** Senders may retry after uncertain delivery. A receiver should make processing idempotent, commonly by recording event IDs.

## Question 12: File upload limit

Which approach best enforces a maximum upload size?

A. Trust the file extension  
B. Count bytes while streaming and stop at the configured limit  
C. Check only the user-supplied filename  
D. Read the entire file into memory and check later

**Answer: B.** Count bytes as they arrive. A declared length or file extension alone is not trustworthy, and buffering huge files can exhaust memory.

## Question 13: HTTP/2

Which feature lets HTTP/2 interleave data from multiple streams over one connection?

A. Multiplexing  
B. DNS aliasing  
C. JSON casting  
D. Browser cookies

**Answer: A.** HTTP/2 multiplexes streams on one connection while retaining the familiar application-level HTTP concepts.

## Question 14: Reverse proxy

Which component commonly routes public requests to internal services on behalf of those services?

A. Reverse proxy  
B. Forward proxy  
C. JSON parser  
D. Browser bookmark

**Answer: A.** A reverse proxy accepts requests for services and forwards them to configured upstreams. A forward proxy represents clients accessing destinations.

## Question 15: Trace

Which observability signal helps locate where time was spent across service calls for one request?

A. Distributed trace  
B. A CSS stylesheet  
C. A file extension  
D. A status phrase alone

**Answer: A.** A trace connects timed spans across services and dependencies.

## Question 16: Safe logging

Which data should normally be excluded from ordinary request logs?

A. Route template  
B. Response status  
C. Bearer token  
D. Request duration

**Answer: C.** A bearer token is a credential. Logging it can allow someone with log access to act as the user.

## Question 17: API contract

What is a core purpose of an OpenAPI description?

A. Describe paths, operations, parameters, request bodies, responses, and schemas  
B. Replace endpoint authorization  
C. Store production passwords  
D. Guarantee every generated client is bug-free

**Answer: A.** A contract makes API behavior explicit for people and tools. It does not automatically secure or correctly implement the service.

## Question 18: Client timeout

A client times out without receiving response headers. What can it conclude?

A. The server definitely returned `504`  
B. The request definitely never reached the server  
C. It did not receive a complete HTTP response before its deadline  
D. The operation definitely did not happen

**Answer: C.** A client timeout does not prove whether the server received or completed the operation. Check logs and design safe retry behavior.

## Question 19: Metric cardinality

Which is a safer metric label for request volume?

A. A route template such as `/customers/{customerId}`  
B. Every unique customer ID  
C. The full authorization token  
D. The whole response body

**Answer: A.** Route templates create a bounded dimension. Unique IDs, tokens, and bodies create cost, privacy, and cardinality problems.

## Question 20: Safe deployment

Which action is a sensible deployment practice?

A. Disable certificate checks when a certificate fails  
B. Deploy gradually, monitor behavior, and keep a tested rollback plan  
C. Commit production credentials for easy setup  
D. Turn off all logs

**Answer: B.** Gradual rollout and monitoring reduce impact and help detect regressions. A tested rollback plan supports recovery.

## Coding challenge: Score a quiz attempt

Write pseudocode that compares a learner's selected answers with a correct-answer list, counts correct responses, and returns both the score and missed question numbers. It should accept zero answers and an empty quiz.

### Solved challenge

```text
function scoreQuiz(correctAnswers, selectedAnswers):
    if length(correctAnswers) != length(selectedAnswers):
        return error("answer_count_mismatch")

    score = 0
    missed = []

    for index from 0 to length(correctAnswers) - 1:
        if uppercase(trim(selectedAnswers[index])) == correctAnswers[index]:
            score = score + 1
        else:
            missed.append(index + 1)

    return {
        "score": score,
        "total": length(correctAnswers),
        "missedQuestions": missed
    }
```

For an empty quiz, the loop runs zero times and returns a score of `0` out of `0`. A real quiz application should validate answer choices before scoring and should not expose the answer key to a client before submission.

## Key takeaways

- HTTP methods, status codes, headers, and bodies each communicate a different part of an exchange.
- Authentication, authorization, and CORS solve different problems.
- Reliable APIs plan for retries, duplicates, invalid input, timeouts, and large files.
- Intermediaries and browser tools are important parts of request debugging.
- Contracts, tests, monitoring, and safe deployment practices reinforce each other.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
