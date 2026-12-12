# Chapter 057 - Configure and Deploy an API Safely

## What you will learn

An API can work correctly on a laptop and still fail or expose data when deployed. Safe deployment means the running service has appropriate network protection, configuration, identity checks, resource limits, monitoring, and a recovery plan.

This chapter gives a beginner's checklist for moving an API from development to a production environment.

## Separate environments

Keep development, test, staging, and production environments separate. They should not accidentally share production databases or credentials. Use fabricated data in development and test environments unless real data is explicitly approved and protected.

Configuration should vary by environment without changing the application code. Examples include database addresses, allowed client origins, feature flags, logging levels, and resource limits. Do not commit environment-specific passwords or private keys into source control.

## Protect communication

Use HTTPS with correctly validated TLS certificates for client-to-service traffic and for sensitive service-to-service communication. Encryption protects data in transit and helps the client confirm it is speaking to the intended server.

Redirect insecure browser traffic where appropriate, and configure browser transport policies deliberately. Do not disable certificate validation to work around a deployment error. Fix certificate names, trust configuration, and expiration instead.

## Manage secrets safely

Secrets include database passwords, signing keys, access tokens, and credentials for external services. Store them in a managed secret store or protected runtime configuration. Apply least privilege, rotate credentials, and restrict which services and people can read them.

Never expose a server secret in browser code, a mobile application bundle, a public repository, an error message, or a log. A secret embedded in client software should be treated as public because users can inspect the software.

If a secret is exposed, remove it from the active configuration and rotate it. Deleting the visible file alone may not remove it from version history, backups, or logs.

## Apply authentication and authorization at the API

Require authentication where data or operations are not public. Check authorization for every protected operation and resource, including object ownership. A gateway can help with shared policy, but the service should not assume that every request is authorized merely because it came through an internal network.

Use separate identities and limited permissions for application services, databases, deployment jobs, and monitoring agents. Avoid broad administrator credentials in the runtime environment.

## Set request and resource limits

Configure limits for:

- Request body and upload size.
- Header size and parameter length.
- Request duration and idle connections.
- Concurrent requests and worker count.
- Database connections and downstream calls.
- Per-user or per-client request rates.
- Queue length and retry attempts.

Rate limits and quotas can reduce accidental overload and abuse. Return consistent responses such as `429` when a caller is limited, and include retry guidance only when the API has a reliable policy. Limits should account for legitimate traffic patterns and should be monitored.

Set timeouts on outbound calls. Without timeouts, a slow dependency can consume all available workers. Use bounded retries for transient failures, add backoff, and avoid retrying non-idempotent operations unless the API has a safe deduplication strategy.

## Configure origins and browser behavior

If browser clients need cross-origin access, allow only the origins and methods required by the product. Do not use a broad wildcard with credentials. CORS is a browser access policy, not a replacement for authorization.

Set correct content types and avoid returning detailed stack traces. Browser-facing responses may need security headers based on how the API and its responses are used. Configure headers intentionally at the application or trusted edge, and verify them in deployment tests.

## Health checks and graceful shutdown

Separate liveness from readiness:

- A liveness check answers whether the process should keep running.
- A readiness check answers whether the instance should receive traffic now.

Readiness may depend on required configuration or dependencies. Avoid a health endpoint that exposes detailed internal information to unauthenticated callers. During shutdown, stop accepting new work, finish or safely cancel active requests, and close connections cleanly.

## Deploy with a rollback plan

A basic release process can:

1. Build an immutable artifact from reviewed source.
2. Run formatting, tests, dependency checks, and configuration validation.
3. Deploy to a test environment and perform smoke tests.
4. Roll out gradually or use a release strategy that limits impact.
5. Watch error rate, latency, saturation, and critical business signals.
6. Roll back or disable the change when agreed thresholds are exceeded.

Database changes need special care. A rollback of application code may not reverse a destructive schema migration. Prefer backward-compatible migrations that allow old and new application versions to coexist during a rollout.

## Backups and recovery

Back up essential data and verify restoration periodically. A backup that has never been restored is an assumption, not a recovery plan. Document who can restore it, how long recovery takes, and what data loss window is acceptable.

Keep deployment and incident procedures accessible to the team. Protect administrative endpoints and deployment credentials with strong authentication and limited access.

## Monitor after deployment

Watch service health after each release. Useful signals include:

- Availability and error rates by endpoint.
- Latency percentiles.
- Rate-limit responses and authentication failures.
- CPU, memory, worker saturation, and connection pools.
- Database and downstream dependency health.
- Queue depth and job failure rate.
- Unexpected traffic or data volume changes.

Logs should help diagnose the release without collecting passwords, tokens, or full sensitive request bodies. Add a deployment version or release identifier to telemetry so a change can be correlated with new behavior.

## Common deployment mistakes

- Committing production secrets into a repository.
- Sharing one database and credential across all environments.
- Disabling TLS certificate checks to make a deployment pass.
- Trusting the gateway as the only place where authorization occurs.
- Setting no timeouts on downstream requests.
- Retrying a state-changing request repeatedly without idempotency protection.
- Exposing detailed stack traces or management routes publicly.
- Deploying without monitoring, tested backups, or a rollback plan.
- Allowing every browser origin when only a few are needed.

## Exercises with solutions

### Exercise 1: Secret in a client bundle

**Question:** A developer puts a database password into JavaScript downloaded by the browser. Is this secret protected?

**Solution:** No. Anyone can inspect client code and recover it. The password must remain on the server and be stored as protected runtime configuration.

### Exercise 2: Slow dependency

**Question:** An API waits forever for a payment service. What deployment and application setting should be added?

**Solution:** Configure a bounded timeout for the outbound call, monitor timeouts, and use carefully bounded retries only where safe. This prevents stalled calls from consuming all application workers.

### Exercise 3: Choose readiness behavior

**Question:** An instance is running, but it has not loaded required configuration. Should it receive production traffic?

**Solution:** No. Its readiness check should fail until it can handle requests correctly, even if its process is alive.

### Exercise 4: Recover a leaked secret

**Question:** A database password was committed and then deleted in a later commit. Is the incident resolved?

**Solution:** No. The credential may remain in version history and other copies. Revoke or rotate it, check access logs, remove exposed copies where appropriate, and use a protected secret store going forward.

### Exercise 5: Plan a risky release

**Question:** A new release causes a sharp increase in server errors. What should the team do?

**Solution:** Follow the release policy: pause rollout or roll back using the tested recovery procedure, then investigate with release identifiers, logs, metrics, and traces. Protect data and preserve evidence while restoring service.

## Coding challenge: Validate production configuration at startup

Write pseudocode that refuses to start an API when required production settings are missing or unsafe. It should validate TLS mode, secret availability, allowed origins, and timeout configuration without printing secret values.

### Solved challenge

```text
function validateConfiguration(config, environment):
    errors = []

    if config.databaseCredential is missing:
        errors.add("database credential is required")

    if environment == "production" and config.tlsEnabled is false:
        errors.add("TLS must be enabled in production")

    if environment == "production" and config.allowedOrigins contains "*":
        errors.add("wildcard origin is not allowed in production")

    if config.outboundTimeoutSeconds <= 0:
        errors.add("outbound timeout must be positive")

    if errors is not empty:
        logError("configuration_invalid", errors)
        stopStartup()

    logInfo("configuration_validated", {"environment": environment})
    startApi()
```

The log reports configuration problems but never prints the credential itself. A production implementation should also validate certificate configuration, resource limits, database permissions, allowed methods, and trusted proxy settings. Do not print secret values as part of validation errors.

## Key takeaways

- Keep environments separate and inject configuration safely at runtime.
- Protect traffic with TLS and keep credentials out of client code, repositories, and logs.
- Enforce authorization at protected operations and use least-privilege identities.
- Apply request limits, timeouts, bounded retries, and rate controls.
- Use readiness checks, gradual deployment, monitoring, and a tested rollback plan.
- Backups matter only when restoration has been tested.

## References

- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
