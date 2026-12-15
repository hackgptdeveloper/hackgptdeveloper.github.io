# The API Authentication and Authorization Rulebook

This rulebook sets out standards for authenticating callers and authorizing their actions on APIs. Where a rule comes from a standard, I cite it. The rest is widely accepted engineering practice.

"MUST" marks a hard rule. "SHOULD" marks a default you need a documented reason to depart from.

## Part 1: Core Concepts

- **Authentication (AuthN)** answers who the caller is.
- **Authorization (AuthZ)** answers what that caller may do, on which resource, and in which context.
- **Identity types.** Users, services (machine-to-machine), and devices each get their own identity and credential type. Never share credentials between them.
- **Zero trust.** Every request is authenticated and authorized, whether it comes from the internet or an internal network.
- **Defense in depth.** The gateway, service, and data layers each enforce checks. No single layer is the only control.

## Part 2: Authentication Rules

1. Use proven standards (OAuth 2.0, OpenID Connect) and a vetted identity provider. Do not invent your own protocol or token format.
2. Serve every endpoint over TLS only. Redirect or reject plain HTTP, and send HSTS headers.
3. Never put credentials, API keys, or tokens in URLs, because URLs end up in logs, browser history, and referrer headers.
4. Never log secrets or tokens. Redact `Authorization` headers.
5. Store passwords with a slow, salted algorithm (Argon2id, scrypt, or bcrypt). Never store them in reversible form.
6. Require MFA for admin and privileged users. Prefer phishing-resistant methods (WebAuthn/passkeys).
7. Rate-limit and lock out (or add progressive delays to) login, token, password-reset, and OTP endpoints to stop credential stuffing and brute force.
8. Return generic error messages ("invalid credentials") so you don't reveal whether an account exists.
9. Give every credential an owner, an expiry, and a rotation path. Revoke immediately on compromise.

## Part 3: Choosing a Credential

| Use case | Recommended approach | Notes |
|---|---|---|
| User sign-in to web or mobile app | OAuth 2.0 Authorization Code + PKCE, with OIDC for identity | Never handle user passwords in third-party clients |
| Service-to-service | OAuth 2.0 client credentials, or mTLS / workload identity | Short-lived tokens, scoped narrowly |
| Third-party developer access | API keys for identification, plus OAuth for delegated user data | Keys alone are not strong authentication |
| High-security or financial APIs | Sender-constrained tokens (mTLS or DPoP) | Stolen tokens become far less useful |
| Server-rendered first-party web app | Server-side session with secure cookie | Cookie rules in Part 5 |

## Part 4: OAuth 2.0 and OIDC Rules

RFC 9700 (January 2025) is the current OAuth 2.0 security best practice. It updates earlier guidance and deprecates insecure modes of operation. Its key recommendations are to always use PKCE, match redirect URIs exactly, avoid the Implicit and Password grants, prefer PAR for high-security deployments, and use sender-constrained tokens (DPoP or mTLS) where possible. [rfc-editor](https://www.rfc-editor.org/rfc/rfc9700.json)

1. Use Authorization Code with PKCE for all interactive clients, public and confidential.
2. Never use the resource owner password credentials grant. [rfc-editor](https://www.rfc-editor.org/rfc/rfc9700.html)
3. Do not use the Implicit grant. It is deprecated. [oauth](https://oauth.net/2/oauth-best-practice/)
4. Match redirect URIs exactly against a pre-registered list. No wildcards.
5. Clients MUST prevent CSRF, for example with the `state` parameter or PKCE. [rfc-editor](https://www.rfc-editor.org/rfc/rfc9700.html)
6. Clients and authorization servers MUST NOT expose open redirectors, meaning URLs that forward the browser to arbitrary URIs taken from a query parameter. [rfc-editor](https://www.rfc-editor.org/rfc/rfc9700.html)
7. Authorization and resource servers SHOULD sender-constrain access tokens, using mutual TLS (RFC 8705) or DPoP (RFC 9449), so stolen tokens can't be replayed. [rfc-editor](https://www.rfc-editor.org/rfc/rfc9700.html)
8. Restrict tokens by audience and scope so one token can't be used against unrelated services. [rfc-editor](https://www.rfc-editor.org/rfc/rfc9700.html)
9. Use short-lived access tokens (minutes). Rotate refresh tokens or sender-constrain them, and detect reuse.
10. Validate the OIDC ID token (signature, `iss`, `aud`, `exp`, `nonce`) in the client. Use the access token only to call APIs, and never treat it as proof of identity.
11. Request the minimum scopes. Scopes describe what a client may ask for, not what a user is permitted to do.

## Part 5: Tokens, JWTs, and Sessions

RFC 8725 is the JWT best-practices document. Its topics include algorithm verification, appropriate algorithms, validating all cryptographic operations, issuer and subject validation, audience validation, not trusting received claims, explicit typing, and mutually exclusive validation rules for different kinds of JWTs. [rfc-editor](https://www.rfc-editor.org/rfc/rfc8725.html)

1. Pin the allowed algorithms on the server. Never let the token header choose, and reject `alg: none`.
2. Verify the signature before reading any claim.
3. Validate `iss`, `aud`, `exp`, `nbf`, and the token type on every request. Allow only small clock skew.
4. Use asymmetric signing (RS256/ES256/EdDSA) when many services verify tokens. Publish keys via JWKS and rotate them.
5. Do not put sensitive data in a JWT payload. Signed tokens are readable by anyone who holds them.
6. Treat claims as input. Check them against your own data when the decision is high-risk.
7. Plan for revocation. Use short lifetimes, a denylist, or token introspection (RFC 7662) for sensitive operations.
8. For cookie sessions, set `Secure`, `HttpOnly`, and `SameSite`. Regenerate the session ID on login and privilege change, and expire sessions on idle and absolute timeouts.
9. In browsers, prefer a backend-for-frontend pattern that keeps tokens out of JavaScript-accessible storage.

## Part 6: API Keys

1. Treat keys as identifiers with limited trust, not as user authentication.
2. Generate them with a cryptographically secure random generator and high entropy.
3. Show a key once, and store only a hash on the server.
4. Scope each key (permissions, IP ranges, rate limits) and give each an expiry.
5. Send keys in headers, never in query strings.
6. Support multiple active keys per client so rotation causes no downtime.
7. Scan repositories and logs for leaked keys, and revoke automatically when one is found.

## Part 7: Authorization Rules

1. **Deny by default.** Access requires an explicit grant.
2. **Enforce on the server, on every request.** Never rely on the client, UI hiding, or the gateway alone.
3. **Check object-level access.** For every ID in a path, query, or body, confirm the caller may access that specific object. This is the most common API flaw (BOLA/IDOR).
4. **Check function-level access.** Admin and sensitive operations need their own role or permission checks. Do not hide them behind obscure URLs.
5. **Check property-level access.** Return and accept only the fields the caller may see or change. Block mass assignment by using explicit allowlists of writable fields.
6. **Derive identity from the token.** Never trust a user ID, role, or tenant ID the client supplies in the body or header.
7. **Isolate tenants.** Put the tenant ID in every query and in data-layer controls, and test cross-tenant access.
8. **Least privilege.** Grant the minimum permissions, for the minimum time, with periodic access reviews.
9. **Centralize policy.** Use a shared authorization library or policy engine (for example OPA or Cedar) so rules live in one place and can be tested and audited.
10. **Pick a model deliberately.**
   - RBAC suits coarse job-based roles.
   - ABAC suits context-dependent rules (department, time, data sensitivity).
   - ReBAC suits sharing and ownership graphs (documents, folders, teams).
11. **Re-authorize on sensitive actions.** Require step-up authentication for money movement, credential changes, and data exports.
12. **Use correct status codes.** Return 401 for missing or invalid authentication and 403 for authenticated but not permitted. For resources whose existence is sensitive, return 404 instead.

## Part 8: API Hardening Around Auth

- **Rate limiting and quotas** per identity, per IP, and per endpoint. Apply tighter limits to authentication and expensive operations.
- **Input validation** against a strict schema (OpenAPI/JSON Schema). Reject unknown fields and enforce types, sizes, and ranges.
- **Prevent injection** with parameterized queries and safe parsers.
- **CORS:** allow only specific trusted origins. Never reflect arbitrary origins with credentials enabled.
- **CSRF:** protect cookie-authenticated endpoints with SameSite cookies and anti-CSRF tokens. Bearer-token APIs are less exposed.
- **Security headers:** `Cache-Control: no-store` on sensitive responses, `X-Content-Type-Options: nosniff`, and a minimal `Content-Type`.
- **Limit data exposure.** Return only what the client needs. Avoid verbose errors and stack traces.
- **Inventory every API,** including old versions, shadow, and debug endpoints. Retire what you don't use, and put identical auth on every version.
- **Validate third-party API responses.** Do not trust upstream data blindly.
- **SSRF:** validate and allowlist any URL your server fetches on a caller's behalf.

## Part 9: Service-to-Service and Gateway Rules

1. Authenticate internal calls with mTLS, workload identity (SPIFFE/SPIRE, cloud IAM), or short-lived signed tokens.
2. Let the gateway handle coarse checks (token validity, rate limits, schema validation). The service MUST still enforce fine-grained authorization.
3. When propagating user identity downstream, pass a token with the right audience (token exchange, RFC 8693). Never forward the original token to every service.
4. Keep secrets in a secrets manager, not in code, images, or environment files in source control. Rotate them automatically.

## Part 10: Logging, Monitoring, and Response

1. Log authentication successes and failures, token issuance, permission denials, and privileged actions. Include the actor, resource, time, and request ID, but no secrets.
2. Alert on anomalies: bursts of 401/403 responses, enumeration of IDs, logins from new geographies, and unusual token use.
3. Keep a documented, rehearsed runbook for key and token compromise: revoke, rotate, assess scope, notify.
4. Retain audit logs in tamper-resistant storage.

## Part 11: Testing and Governance

- Write automated tests for every endpoint covering: no token, expired token, wrong audience, wrong tenant, wrong role, and tampered IDs.
- Include authorization tests in CI and treat failures as release blockers.
- Run static analysis, dependency scanning, and secret scanning on every commit.
- Run regular penetration tests focused on the OWASP API Security Top 10, especially broken object-level, function-level, and property-level authorization, and broken authentication.
- Review the design of each new API or scope with a threat model (STRIDE or similar).
- Keep dependencies and identity-provider configurations patched and reviewed.

## Part 12: Pre-Release Checklist

- [ ] TLS everywhere, HSTS on
- [ ] Authorization Code + PKCE, no Implicit or Password grants
- [ ] Exact redirect URI matching
- [ ] Tokens short-lived, audience- and scope-restricted, sender-constrained where possible
- [ ] JWT algorithms pinned, and `iss`, `aud`, and `exp` validated
- [ ] Deny-by-default authorization with object-, function-, and property-level checks
- [ ] Identity and tenant derived from the token, not the request body
- [ ] Rate limits and lockouts on auth endpoints
- [ ] Secrets in a vault, rotated, never logged
- [ ] Schema validation, strict CORS, and no verbose errors
- [ ] Audit logging, alerts, and a compromise runbook
- [ ] Authorization tests in CI, and an API inventory with deprecated versions retired

## Reference Standards

- RFC 9700, OAuth 2.0 Security Best Current Practice (January 2025) [rfc-editor](https://www.rfc-editor.org/rfc/rfc9700.json)
- RFC 8725, JSON Web Token Best Current Practices (February 2020) [rfc-editor](https://www.rfc-editor.org/rfc/rfc8725.json)
- RFC 8705 (mTLS) and RFC 9449 (DPoP) for sender-constrained tokens [rfc-editor](https://www.rfc-editor.org/rfc/rfc9700.html)
- OWASP API Security Top 10 and the OWASP OAuth2 Cheat Sheet [cheatsheetseries.owasp](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html)

