# Chapter 038 - Use Cookies and Sessions

## Goal

HTTP requests are independent messages, so web applications need a way to associate later requests with a signed-in session. Cookies can carry a session identifier between a browser and a server. This chapter explains the basic flow, cookie attributes, and common security concerns.

## What is a cookie?

A cookie is a small name-value pair that a server can ask a browser to store. The browser can send it back on later requests that match the cookie's scope and policy.

The server can return a cookie with a response header:

```http
Set-Cookie: session_id=placeholder; Secure; HttpOnly; SameSite=Lax
```

The browser may then include the cookie on a later request:

```http
Cookie: session_id=placeholder
```

The placeholder has no real authentication value.

## Session identifier flow

A common server-side session flow is:

1. The user authenticates successfully.
2. The server creates a session record with appropriate expiration and permissions.
3. The server sends a random session identifier in a cookie.
4. The browser sends the cookie with later matching requests.
5. The server looks up the session, identifies the principal, and checks authorization.
6. The server expires or revokes the session when required, such as on sign-out or risk detection.

The cookie usually contains an identifier, not the user's password or an entire privileged record. The server controls the session state and can invalidate it.

## Cookie attributes

- **Secure:** send the cookie only over secure transport such as HTTPS.
- **HttpOnly:** prevent ordinary browser scripts from reading the cookie. This reduces some token theft risk but does not prevent all effects of script injection.
- **SameSite:** restrict cross-site cookie sending according to a policy such as `Lax` or `Strict`. `None` generally requires `Secure` and should be used deliberately.
- **Path:** limits which request paths receive the cookie.
- **Domain:** controls which hosts can receive it. Use the narrowest suitable scope.
- **Max-Age` or `Expires`:** controls cookie lifetime in the browser.

Server-side expiration should also be enforced. A browser cookie that remains present does not prove the server session is valid.

## Cookies and CSRF

Browsers automatically attach matching cookies, which can create cross-site request forgery risk. A malicious site may try to cause a signed-in browser to submit an unwanted request to another site.

Defenses can include SameSite settings, anti-CSRF tokens, origin checks, and designing state-changing operations to require explicit intent. No single setting is appropriate for every application. `HttpOnly` protects cookie reading by scripts but does not by itself prevent a browser from sending the cookie.

## Cookies and cross-origin API calls

Cross-origin requests that include credentials require careful browser and server configuration. The server must explicitly allow the requesting origin and credentials under the browser's CORS rules. Wildcard origins cannot be combined with credentialed access. A later chapter explains CORS in detail.

## Session fixation and rotation

After authentication or privilege changes, the server should rotate the session identifier so an attacker cannot reuse a previously known identifier. Use unpredictable identifiers, invalidate old sessions when appropriate, and protect session data on the server.

## Cookies versus bearer headers

Cookies are often convenient for browser sessions because the browser manages sending them. They also create CSRF considerations. Bearer tokens in authorization headers are generally attached by application code and have different storage risks, especially in browser script environments. Choose based on client type and threat model rather than assuming one is always safer.

## Solved exercises

### Exercise 1: What does HttpOnly do?

Does `HttpOnly` stop the browser from sending a cookie with a request?

**Solution:** No. It prevents ordinary page scripts from reading the cookie. The browser can still attach the cookie to matching requests.

### Exercise 2: Does a cookie prove authorization?

A request includes a session cookie. Can the server skip checking what the session user may do?

**Solution:** No. The server must validate the session and perform authorization for the requested resource and action.

### Exercise 3: What is the CSRF concern?

Why can automatic cookie sending create a CSRF risk?

**Solution:** A browser may attach a valid cookie to a request initiated by another site. The server should use appropriate CSRF protections for state-changing actions.

## Solved coding challenge: Set a session cookie safely

**Challenge:** Write an illustrative response header for a session cookie that should be sent only over HTTPS, should not be readable by ordinary scripts, and should use a restrictive same-site policy.

**Solution:**

```http
Set-Cookie: session_id=placeholder; Path=/; Secure; HttpOnly; SameSite=Strict
```

The application should also set appropriate expiration, rotate the session identifier after authentication, enforce server-side expiration, and add CSRF protection appropriate to its workflow. The exact SameSite policy depends on required cross-site navigation and sign-in flows.

## Chapter checkpoint

- A cookie can carry a session identifier across browser requests.
- Keep session state on the server when the design calls for revocation and control.
- Use Secure, HttpOnly, SameSite, scope, and lifetime attributes deliberately.
- Automatic cookie sending creates CSRF considerations.
- Cookies do not replace authentication checks or authorization decisions.
- Next, understand browser cross-origin requests.

## References

- [MDN: HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
