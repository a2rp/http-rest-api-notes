# Chapter 049 - Understand Proxies, Gateways, Load Balancers, and CDNs

## What you will learn

When an application sends an HTTP request, it may pass through one or more systems before reaching the service that handles it. This chapter explains the common middle layers in beginner-friendly terms: forward proxies, reverse proxies, load balancers, API gateways, and content delivery networks.

After this chapter, you will be able to follow a request through these components, understand the jobs they may perform, and know what to inspect when a response seems unexpected.

## The basic picture

Imagine a customer sending a parcel to a shop. A courier hub may check the address, choose a route, group parcels, or keep a frequently requested item nearby. Web infrastructure has similar helpers, but they process network requests and responses.

```text
Browser or app -> network intermediary -> application service -> data store
```

The intermediary might be optional, and one product can perform several of these roles. The names describe responsibilities rather than a guarantee that every system is built the same way.

## Forward proxy

A forward proxy acts on behalf of a client. The client sends traffic through the proxy, which then contacts the destination. Organizations may use forward proxies to apply outbound access rules, inspect permitted traffic, or provide a shared network exit.

```text
Client -> forward proxy -> destination server
```

The destination may see the proxy's network address. A forward proxy is usually configured on the client side or on the client's network. Do not assume that a proxy makes traffic private or safe by itself. The proxy operator may be able to observe metadata or traffic, depending on encryption and configuration.

## Reverse proxy

A reverse proxy sits in front of one or more services and accepts requests on their behalf.

```text
Client -> reverse proxy -> service A or service B
```

It can route requests by hostname or path, terminate encrypted connections, apply request size limits, compress responses, or hide internal service addresses. The application can still be responsible for authentication and authorization. A reverse proxy must be configured to pass trustworthy request information safely.

### Example routing

```text
/api/orders/*  -> orders service
/api/catalog/* -> catalog service
/assets/*      -> static asset service
```

The client sees one public application address. Internally, the proxy selects a destination based on configured rules.

## Load balancer

A load balancer distributes requests across multiple healthy service instances. This can help handle traffic and keep a service available when one instance is unhealthy.

```text
                 +-> service instance A
Client -> balancer +-> service instance B
                 +-> service instance C
```

Common strategies include round robin, least active requests, or selection based on a health check. The exact strategy is implementation-specific. If a service stores a user's session only in local memory, sending the next request to a different instance can cause problems. Shared session storage or stateless request handling is often easier to scale.

### Health checks

A health check asks an instance whether it is ready to receive traffic. A useful readiness check should test the dependencies needed for the service to do its work, without being so fragile that a temporary optional dependency removes every instance from rotation.

## API gateway

An API gateway is a reverse-proxy-like entry point focused on API traffic. Depending on its design, it can route requests, verify tokens, enforce rate limits, transform data, or collect metrics.

```text
Mobile app -> API gateway -> customer service
                         -> billing service
                         -> inventory service
```

A gateway can centralize common edge behavior, but it can also become a critical dependency. Keep routing and security rules understandable, monitor gateway health, and decide clearly which checks belong at the gateway and which must also be enforced by the service.

For example, a gateway might validate that a token is well formed, while the service checks whether the authenticated user is allowed to view a particular account. Authentication identifies the caller. Authorization decides what that caller may do.

## Content delivery network

A content delivery network (CDN) serves cached content from locations closer to users. It is especially useful for static files such as images, stylesheets, scripts, and public downloads. Some CDNs can also cache selected API responses or provide edge security features.

```text
User -> nearby CDN cache -> origin server if content is not cached
```

If a valid cached copy exists, the CDN can respond without contacting the origin. If not, it may fetch the resource from the origin and keep a copy according to caching rules.

### Cache safety matters

Public product imagery is often a reasonable cache candidate. A private account response usually must not be shared between users. Cache policy should account for whether content is public, how fresh it must be, and whether a response varies by request headers or identity.

Never assume that a CDN automatically knows which data is private. Incorrect cache keys or rules can expose one user's response to another user.

## How the pieces can work together

```text
Client
  -> CDN for public cached assets
  -> reverse proxy or load balancer
  -> API gateway routes /api/*
  -> application service
  -> database or other dependency
```

This is one possible design, not a required recipe. A small project may use only a web server and one application process. A larger service may use many of these layers.

## Headers and request identity

Intermediaries may add or forward headers that describe the original host, protocol, or client address. These values are useful for logs and application behavior, but they can be forged if the application accepts them from arbitrary clients.

Only trust forwarding headers when they were added by a known proxy and the network path prevents clients from bypassing that proxy. Configure the trusted proxy boundary explicitly. Do not use a client-supplied address header as an authentication credential.

## Debugging a request through intermediaries

When a request fails, trace it hop by hop:

1. Confirm the client sent the expected method, path, headers, and body.
2. Check whether DNS and network routing reach the public entry point.
3. Inspect proxy or gateway logs for route selection, rejected size, rate limit, or authentication results.
4. Check load balancer health and which service instance received the request.
5. Check application logs and downstream dependency health.
6. Compare cache headers and cache status if a CDN is involved.
7. Use a request ID to connect logs across layers, while ensuring it contains no secret data.

An intermediary can generate its own error response. A `502` or `503` may come from a gateway or proxy rather than from application code. Check response headers and logs instead of guessing from the status alone.

## Common misconceptions

- **“A reverse proxy and a forward proxy are the same.”** A forward proxy represents clients; a reverse proxy represents services.
- **“An API gateway removes the need for service security.”** Each service still needs appropriate authorization and input checks.
- **“A load balancer fixes slow application code.”** It can distribute work, but inefficient requests or overloaded dependencies still need attention.
- **“A CDN can cache every response.”** Private, personalized, or rapidly changing responses need careful cache rules.
- **“Forwarded client IP headers are automatically trustworthy.”** Trust depends on a controlled proxy chain and explicit configuration.
- **“Every HTTP error is generated by the application.”** Proxies, gateways, CDNs, and load balancers can return errors too.

## Exercises with solutions

### Exercise 1: Choose the role

**Question:** A company configures employee laptops to send outbound web traffic through a filtering service. What role is that service playing?

**Solution:** It is acting as a forward proxy because it represents clients accessing destinations.

### Exercise 2: Route by path

**Question:** Requests beginning with `/api/payments/` should reach the payment service. Which component commonly applies this public-to-internal routing rule?

**Solution:** A reverse proxy or API gateway can route requests by path. The selected component depends on the system design.

### Exercise 3: Find a cache risk

**Question:** A CDN caches `/api/profile` without considering the logged-in user. What could happen?

**Solution:** One user's private profile could be served to another user. The response should not be shared unless the cache key and privacy policy safely distinguish users, and private responses are commonly marked to prevent shared caching.

### Exercise 4: Interpret a gateway error

**Question:** A client receives `503`, and no matching request appears in application logs. What should you inspect?

**Solution:** Inspect the gateway, proxy, and load balancer logs and their health checks. An intermediary may have rejected or failed to forward the request before it reached the application.

### Exercise 5: Evaluate a forwarded address

**Question:** An application receives a header claiming the caller's address. Can it use that value to grant admin access?

**Solution:** No. Such a header is not proof of identity and may be client-controlled unless a trusted proxy replaces it. Admin access must use proper authentication and authorization.

## Coding challenge: Trace a request across services

Write pseudocode for a request tracker. It should assign or preserve a request ID, record the chosen route and service instance, and return a generic gateway error if no healthy instance is available. Never log an authorization token.

### Solved challenge

```text
function handleIncoming(request):
    requestId = request.header["Request-Id"]
    if requestId is missing or invalid:
        requestId = createRandomRequestId()

    route = findRoute(request.method, request.path)
    if route is missing:
        logInfo(requestId, "route_not_found")
        return response(404, {"error": "route_not_found"})

    instance = chooseHealthyInstance(route.service)
    if instance is missing:
        logWarning(requestId, "no_healthy_instance", route.service)
        return response(503, {"error": "service_unavailable"})

    logInfo(requestId, "forward_request", route.service, instance.id)
    upstreamRequest = copyAllowedRequestFields(request)
    upstreamRequest.header["Request-Id"] = requestId
    result = sendTo(instance, upstreamRequest)
    logInfo(requestId, "upstream_response", result.status)
    return addHeader(result, "Request-Id", requestId)
```

In a real gateway, authentication data may need to be forwarded securely to the service. The example never writes it to logs and illustrates that request forwarding should use an explicit allowlist, not blindly copy every incoming header. Error details sent to clients should avoid exposing internal hostnames or implementation data.

## Key takeaways

- Proxies and gateways sit between clients and services and can route or control traffic.
- Load balancers distribute work across healthy instances.
- CDNs cache selected content closer to users, but private data needs careful cache rules.
- Trust forwarded headers only across a configured trusted proxy chain.
- Diagnose errors at each hop because intermediaries can create responses before application code runs.
- Use request IDs to follow an exchange across systems, and keep credentials out of logs.

## References

- [MDN: HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
