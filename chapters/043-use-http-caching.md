# Chapter 043 - Use HTTP Caching

## Goal

HTTP caching stores a response so it can be reused instead of repeatedly contacting the origin server. Caching can reduce latency and server work, but incorrect caching can show stale or private data to the wrong caller. This chapter introduces cache types and the headers that control them.

## What a cache does

A cache keeps a response for later use. A browser cache is private to one user. A shared cache, such as a proxy or edge cache, can serve responses to many users. The API must choose caching rules that match the data's sensitivity and how quickly it changes.

```text
Client -> cache -> origin API
          |         |
          |<--------| fetch and store when permitted
          |         |
Client <- cached response on a later request, if still usable
```

Not every response is suitable for caching. Authentication, cookies, query parameters, `Vary`, and cache directives can affect whether a response is reusable.

## Cache-Control response directives

The response `Cache-Control` header communicates caching policy.

### max-age

`max-age=60` allows a response to be considered fresh for 60 seconds, subject to other rules. After freshness expires, a cache may need to revalidate with the origin.

### private

`private` indicates that a response is intended for a single user and must not be stored by a shared cache. A private browser cache may be able to store it under the applicable rules.

### no-store

`no-store` tells caches not to store the request or response. It is useful when storage is not appropriate, but it is not a complete privacy or transport-security guarantee. A malicious or misconfigured intermediary may not follow the directive, and it does not replace HTTPS or access controls.

### no-cache

`no-cache` does not mean “never store.” It tells a cache not to reuse the stored response without successful validation. The distinction between `no-cache` and `no-store` matters.

### s-maxage

`s-maxage` can specify freshness for shared caches separately from private caches. Use it only when the response may safely be shared.

## Choose policy by data type

Public catalog data that changes occasionally may be cacheable for a short period:

```http
Cache-Control: public, max-age=300
```

Personalized data should not be exposed to shared caches. A private response might use:

```http
Cache-Control: private, max-age=30
```

Highly sensitive data might use:

```http
Cache-Control: no-store
```

The correct policy depends on privacy, freshness, and the application's threat model. A directive is not a substitute for correct authorization.

## Vary and response selection

If a response changes based on a request header, `Vary` tells caches that the header affects the cached representation:

```http
Vary: Accept-Language
```

Without the right variation, a cache might return a representation selected for a different request. Use `Vary` carefully because too many variants reduce cache efficiency.

Query strings commonly form part of a cache key, but cache configuration can alter that behavior. Ensure filters or tenant identifiers that change the response are not accidentally ignored by an intermediary.

## Cache invalidation after changes

When a resource changes, a previously cached response may remain fresh until its freshness period ends or another invalidation mechanism takes effect. Use suitable freshness windows and validators. Some deployments purge cache entries explicitly after changes, while others tolerate a short period of staleness.

Do not assume that deleting a database record automatically removes every cached copy. Cache behavior must be part of the API and deployment design.

## Request directives

A client can send cache directives to influence how a cache handles a request. For example, a request can ask for validation before reusing a stored response. The server and intermediaries apply rules from the request, response, and cache configuration together.

Clients should not add cache-bypass directives as a routine way to fix stale data without understanding the API's policy.

## Solved exercises

### Exercise 1: no-store or no-cache?

Which directive tells caches not to store a response at all: `no-store` or `no-cache`?

**Solution:** `no-store` tells caches not to store it. `no-cache` permits storage but requires validation before reuse.

### Exercise 2: Can shared cache store private data?

A response contains `Cache-Control: private`. Should a shared cache store it for many users?

**Solution:** No. `private` indicates that shared caches must not store the response as a shared representation.

### Exercise 3: Is no-store enough for privacy?

Can an API rely on `Cache-Control: no-store` alone to protect a sensitive response?

**Solution:** No. It is one cache instruction, not a complete privacy guarantee. Use HTTPS, authorization, secure storage, and careful handling of logs and intermediaries.

## Solved coding challenge: Choose a cache policy

**Challenge:** Choose illustrative policies for a public list of categories that changes every few minutes and a private payment confirmation.

**Solution:**

```http
Public categories:
Cache-Control: public, max-age=300

Private payment confirmation:
Cache-Control: no-store
```

The public list can be cached briefly if it contains no user-specific data. The payment response should not be stored by caches. The payment endpoint still needs authentication, authorization, HTTPS, and careful logging rules.

## Chapter checkpoint

- Caches can improve speed and reduce repeated work.
- Private browser caches and shared caches have different privacy implications.
- `no-store` means do not store; `no-cache` means validate before reuse.
- `private`, `max-age`, `s-maxage`, and `Vary` influence reuse.
- Cache policy must match data sensitivity and freshness needs.
- Next, use entity tags for conditional requests.

## References

- [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
