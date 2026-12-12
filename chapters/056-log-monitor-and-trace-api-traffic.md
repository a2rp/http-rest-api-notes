# Chapter 056 - Log, Monitor, and Trace API Traffic

## What you will learn

An API can appear healthy from one request and still be slow or unreliable for many users. Observability helps a team understand what a service is doing by collecting logs, metrics, and traces.

This chapter explains what each signal is for, how to connect activity across services, what to monitor, and how to avoid collecting sensitive information.

## Three useful signals

### Logs

Logs are timestamped records of events. A structured log might record that a request completed, which route handled it, how long it took, and what status was returned.

```json
{
  "event": "http_request_completed",
  "request_id": "req_a71d",
  "method": "GET",
  "route": "/orders/{orderId}",
  "status": 200,
  "duration_ms": 42
}
```

Structured fields are easier to filter and aggregate than a long unstructured sentence. Use a route template instead of a raw path containing user IDs when possible.

### Metrics

Metrics are numeric measurements collected over time. Useful API metrics include:

- Request count by route, method, status class, and service.
- Error rate.
- Latency percentiles such as median, 95th percentile, and 99th percentile.
- In-flight requests and queue depth.
- Dependency failures and timeout counts.
- Resource use such as CPU, memory, and connection pool usage.

An average latency can hide a slow tail. If most requests take 30 ms but a small group takes several seconds, a percentile helps reveal the problem.

### Traces

A distributed trace follows one operation through multiple services. Each trace contains spans, which represent timed work such as an API request, a database query, or a call to another service.

```text
incoming request span
  -> inventory service span
  -> database span
  -> payment service span
```

Traces can show where time was spent and where an error occurred. They are especially useful when one user action crosses several services.

## Correlate a request across layers

A request ID or trace context can help connect a client report to gateway, service, and dependency records. Generate or validate a correlation ID at a trusted boundary and pass it through the internal call chain.

Do not treat a caller-supplied request ID as trusted identity. Validate its length and character set, or create a new ID and retain the caller's value only as separate, sanitized metadata. Never put passwords, access tokens, or personal details into a correlation ID.

When handling an error, a service can return a safe request ID to the client. The client can provide it to support staff, who can search internal logs without receiving the full private trace.

## Measure the right things

Monitoring should connect technical health to user-visible behavior. A practical API dashboard may include:

- Total requests and traffic changes.
- Success and error rates by route.
- Latency percentiles by route.
- Rate-limit rejections.
- Timeout and retry counts.
- Dependency availability and latency.
- Queue depth and oldest message age for asynchronous work.
- Saturation signals such as worker count, CPU, memory, and connection pools.

Choose alerts that indicate a real service problem and include enough context to act. An alert that fires for every brief fluctuation causes fatigue. An alert that triggers only after users have been affected for a long time is too slow.

## Latency percentiles and service objectives

An objective can state a user-facing target, such as the fraction of requests that should complete successfully within an agreed time window. Track the same indicators used by that objective. For example, a service can monitor availability and a latency percentile for its most important routes.

Do not set a target only because a chart looks attractive. Base it on product needs, dependency behavior, and the cost of failure. Keep an error budget or other agreed mechanism to balance reliability work with feature changes.

## Redact and limit telemetry

Logs and traces can expose data just like an application database. Avoid recording:

- Passwords, access tokens, cookies, or private keys.
- Full payment details or sensitive personal information.
- Complete request bodies by default.
- Raw query values that may contain personal data or secrets.
- Internal error messages that reveal credentials or infrastructure details.

Use allowlisted fields, redaction, sampling, access controls, and retention limits. If payload capture is required for a specific diagnostic, use a safe test environment or explicit short-lived controls and remove the data afterward.

## Cardinality and cost

Metric labels should come from a bounded set, such as route template, status class, and service name. Avoid using user IDs, request IDs, raw URLs, or arbitrary error messages as metric labels. Each unique label combination can create a separate time series, increasing storage and query cost.

Request IDs belong in logs and traces, not usually in metric dimensions. Use sampling for high-volume traces while preserving errors and representative slow requests according to a documented policy.

## Common misconceptions

- **“Logs, metrics, and traces are interchangeable.”** Logs describe events, metrics summarize measurements, and traces show a request path across timed spans.
- **“More telemetry is always better.”** Excess data costs money and can expose private information.
- **“A request ID proves who made the request.”** It is a correlation value, not an authentication factor.
- **“Average latency tells the whole story.”** Tail percentiles reveal slow experiences hidden by averages.
- **“Metric labels can include any value.”** High-cardinality labels create operational and cost problems.
- **“A trace should contain every request body.”** Bodies may contain credentials or personal data and should be excluded by default.

## Exercises with solutions

### Exercise 1: Pick the signal

**Question:** Which signal is most useful for seeing whether the 95th percentile latency rose over the last hour?

**Solution:** A metric is the natural choice because it records numeric measurements over time. Traces can then help investigate example slow requests.

### Exercise 2: Follow a slow request

**Question:** An API request spends 20 ms in the gateway, 50 ms in the application, and 900 ms in a database span. Where should you investigate first?

**Solution:** Investigate the database query and its dependencies first because the trace shows that span accounts for most of the request duration.

### Exercise 3: Improve a metric label

**Question:** A metric label contains every customer's unique ID. Why is this a problem, and what can replace it?

**Solution:** It creates extremely high cardinality and may expose identity data. Use bounded labels such as route template, plan class, or region when those dimensions are necessary.

### Exercise 4: Decide what not to log

**Question:** A failed request includes a bearer token in its headers. Should the token be copied into an error log for debugging?

**Solution:** No. Log a safe error category and request ID. Redact credentials and use controlled diagnostics that do not expose the token.

### Exercise 5: Interpret an average

**Question:** Average latency is 40 ms, but the 99th percentile is 4 seconds. Is the API fast for every user?

**Solution:** No. A small but important set of requests is very slow. Investigate tail traces, specific routes, dependencies, and load conditions.

## Coding challenge: Instrument an API request safely

Write pseudocode that records a request's route, status, duration, and request ID. It should produce a metric and a structured log without recording credentials or a raw personal path.

### Solved challenge

```text
function handleRequest(request):
    startedAt = monotonicClock.now()
    requestId = validateOrGenerateRequestId(request.header["Request-Id"])
    routeTemplate = matchRouteTemplate(request.method, request.path)

    try:
        response = dispatch(request)
        return response
    catch error:
        response = mapToSafeErrorResponse(error)
        return response
    finally:
        duration = monotonicClock.now() - startedAt
        status = response.status

        metrics.increment("http_requests_total", {
            "route": routeTemplate,
            "method": request.method,
            "status_class": floor(status / 100) + "xx"
        })
        metrics.observe("http_request_duration_ms", duration, {
            "route": routeTemplate,
            "method": request.method
        })
        logs.info("http_request_completed", {
            "request_id": requestId,
            "route": routeTemplate,
            "method": request.method,
            "status": status,
            "duration_ms": duration
        })
```

The metric labels use bounded route templates rather than raw paths or user IDs. The log excludes request bodies, cookies, and authorization headers. A production implementation should ensure the response variable is always initialized and should emit a safe request ID back to the caller if the API contract supports it.

## Key takeaways

- Use logs for events, metrics for trends, and traces for request paths across components.
- Correlation IDs help connect records but do not establish caller identity.
- Track error rates and latency percentiles, not only traffic and average duration.
- Use bounded metric labels and avoid credentials or private payloads in telemetry.
- Alerts should be actionable, tied to user impact, and reviewed for noise.

## References

- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
