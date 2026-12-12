# Chapter 042 - Control Traffic with Rate Limits

## Goal

Rate limits control how frequently a client can use an API. They help protect service capacity, prevent accidental request loops, and enforce fair-use policies. This chapter explains common limit dimensions and how clients and servers should respond.

## Rate limit and quota

A **rate limit** restricts requests over a period, such as a maximum number per minute. A **quota** can restrict total usage over a longer period, such as requests per day or storage per month. APIs may use both.

Limits can be based on a user, API key, organization, IP address, endpoint, or a combination. IP-only limits can affect many people behind one network and should be used with care.

## Common algorithms

- **Fixed window:** counts requests during fixed time blocks. It is simple but can allow a burst across a window boundary.
- **Sliding window:** estimates or counts usage over a moving interval, smoothing boundary bursts.
- **Token bucket:** grants tokens over time and allows a limited burst when tokens have accumulated.
- **Leaky bucket:** processes requests at a steady rate and queues or rejects excess work.

The implementation detail can vary. The API contract should communicate the observable limits and how callers should respond.

## Rate limit response

When a client exceeds a limit, the API commonly returns `429 Too Many Requests`:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/json

{"error":{"code":"rate_limited","message":"Try again later."}}
```

`Retry-After` can indicate how long to wait. Some APIs provide additional limit and remaining-quota fields. Treat those values according to the API contract.

## Client behavior

When rate-limited, a client should:

1. Stop sending the same request rapidly.
2. Honor `Retry-After` when present.
3. Use exponential backoff with random jitter for retryable operations.
4. Limit concurrent requests and avoid duplicate work.
5. Avoid retrying permanent errors such as invalid input.
6. Surface a useful message if the user must wait or reduce activity.

Retries without backoff can amplify an outage. If many clients retry at the same exact time, they can create another traffic spike. Jitter spreads retries over a period.

## Server behavior

A server should apply limits consistently and early enough to protect expensive work. It should distinguish authenticated users or API clients where possible, set sensible defaults, and document the policy. Protect costly endpoints more carefully than simple cached reads.

Rate limits should not be the only abuse defense. Combine them with authentication, authorization, input bounds, concurrency controls, monitoring, and business-level checks.

## Avoid revealing sensitive limit data

Limit responses should not disclose internal thresholds or another user's usage. A user may need to know when access can resume, but the server should avoid exposing information that helps bypass controls.

## Solved exercises

### Exercise 1: Interpret Retry-After

A response has `429 Too Many Requests` and `Retry-After: 30`. What should the client generally do?

**Solution:** Wait at least the indicated period before retrying, then retry only if the operation is safe or otherwise protected against duplication.

### Exercise 2: Why add jitter?

Why might a client add a random delay to exponential backoff?

**Solution:** Jitter prevents many clients from retrying simultaneously and causing another synchronized traffic spike.

### Exercise 3: Is rate limiting enough?

Can a service rely only on rate limits to protect an endpoint that updates another user's account?

**Solution:** No. It must also authenticate the caller and authorize the requested operation on that specific account.

## Solved coding challenge: Add safe retry behavior

**Challenge:** Write pseudocode for a client that receives `429`, respects `Retry-After`, and avoids retrying more than three times.

**Solution:**

```text
attempt = 0
while attempt < 3:
    response = send request
    if response.status != 429:
        handle response and stop

    delay = parse Retry-After if present
    if delay is absent:
        delay = exponential backoff with random jitter
    wait delay
    attempt = attempt + 1

show a rate limit message if the limit continues
```

The client should also confirm that retrying the operation cannot duplicate a state change. A retry count and total deadline should prevent the request from looping forever.

## Chapter checkpoint

- Rate limits restrict traffic over a period; quotas can restrict longer-term usage.
- Limits may be scoped by user, key, organization, endpoint, or network.
- `429` and `Retry-After` can guide client behavior.
- Use bounded retries, exponential backoff, and jitter.
- Rate limiting complements authentication, authorization, and validation.
- Next, learn HTTP caching.

## References

- [RFC 6585: Additional HTTP Status Codes (429)](https://www.rfc-editor.org/rfc/rfc6585)
