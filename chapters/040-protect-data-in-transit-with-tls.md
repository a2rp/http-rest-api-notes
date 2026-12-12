# Chapter 040 - Protect Data in Transit with TLS

## Goal

TLS protects communication between a client and a server. HTTPS is HTTP carried through a TLS-protected connection. This chapter explains what TLS can protect, what it cannot guarantee, and how to handle certificates and credentials safely.

## What TLS provides

When correctly configured and verified, TLS helps provide:

- **Confidentiality:** observers on the network cannot read protected traffic easily.
- **Integrity:** changes to protected traffic can be detected.
- **Server authentication:** the client can verify that it reached the intended server identity.

TLS protects data while it travels between endpoints. It does not prove that the API's business logic is correct, that the user is authorized, or that the server will store data safely.

## HTTPS connection outline

For an HTTPS API, a simplified flow is:

1. The client connects to the service.
2. The client and server negotiate TLS settings and cryptographic keys.
3. The client validates the server's certificate chain and hostname.
4. HTTP messages travel through the protected connection.

The actual protocol exchange is more detailed. Use a maintained TLS and HTTP implementation rather than writing cryptographic code yourself.

## Certificate validation

The client should verify that:

- The certificate is valid for the requested hostname.
- The certificate chains to a trusted authority in the client's trust store.
- The certificate is within its validity period and meets applicable validation rules.
- The connection uses the intended hostname rather than an untrusted redirect target.

Do not turn off certificate verification to make an error disappear. Doing so can allow an attacker to impersonate the API and capture credentials or modify data. Fix the certificate, trust store, hostname, or local development setup instead.

## Protect credentials with HTTPS

Send passwords, API keys, session cookies, and bearer tokens only over HTTPS. A credential can be copied and reused if exposed. Validate certificates before sending secrets and redact sensitive headers from application and proxy logs.

Avoid sending credentials in URLs. URLs are commonly recorded in logs, histories, analytics, and copied links even when the transport is encrypted.

## TLS termination at a proxy

An API may terminate TLS at a load balancer or reverse proxy. If the proxy then forwards traffic to an application server, protect that internal hop according to the deployment threat model. Network isolation alone may not be sufficient if the internal network contains untrusted workloads or crosses infrastructure boundaries.

The application should trust forwarded protocol and client-address headers only from known proxies. Otherwise, an attacker may spoof them. Configure secure cookies and redirect behavior based on trusted request metadata.

## HTTP redirects and secure transport

If a service redirects HTTP traffic to HTTPS, clients should not send sensitive credentials over the unencrypted first request. Configure clients and applications to use the HTTPS URL directly. Server-side redirects are not a substitute for secure client configuration.

Secure applications should use maintained protocol versions and configurations supported by their client base and security policy. Remove obsolete protocol options through deliberate deployment configuration and testing.

## Mutual TLS

Some service-to-service deployments use mutual TLS, where both sides present certificates. This can authenticate a client at the transport layer. It does not remove the need for application authorization, certificate lifecycle management, or careful identity mapping.

Mutual TLS is an operational choice. It requires secure certificate issuance, distribution, rotation, and revocation procedures.

## Local development

Local development can use a trusted local certificate or a deliberately isolated test setup. Avoid training developers to ignore certificate warnings or disable validation globally. Keep development credentials separate from production credentials.

## Solved exercises

### Exercise 1: What does TLS verify?

If the server certificate is valid for the hostname, does that prove the caller may delete an order?

**Solution:** No. Certificate validation helps the client authenticate the server. The API must separately authenticate the caller and authorize deletion of the order.

### Exercise 2: Should a bearer token go over HTTP?

Can a client send a bearer token over plain HTTP and rely on the token's randomness for protection?

**Solution:** No. A token can be captured and reused if transmitted without transport protection. Send it over HTTPS and validate the server certificate.

### Exercise 3: Should internal proxy traffic always be plaintext?

TLS ends at a reverse proxy. Is every request automatically protected from the proxy to the application server?

**Solution:** No. The internal hop is a separate connection and should be protected according to the deployment threat model.

## Solved coding challenge: Fix insecure client settings

**Challenge:** A client uses an HTTPS URL but disables certificate verification and logs the full authorization header. Write a correction checklist.

**Solution:**

```text
1. Re-enable certificate chain and hostname validation.
2. Fix the server certificate or trusted development certificate setup.
3. Continue using the correct HTTPS hostname directly.
4. Redact the authorization header from application and proxy logs.
5. Rotate any credential that may already have been exposed.
6. Keep separate credentials for development and production.
```

## Chapter checkpoint

- HTTPS carries HTTP over TLS.
- TLS protects data in transit and helps the client verify the server identity.
- Keep certificate verification enabled and correct trust problems at their source.
- Secure proxy-to-application traffic according to deployment needs.
- TLS does not replace authentication, authorization, or safe application behavior.
- Next, study common API security risks.

## References

- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
