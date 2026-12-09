# JWT Pizza Penetration Test Report

## Participants

- Peer 1: Fernando Messer
- Peer 2: Luke

## Self attacks

### Peer 1: Fernando Messer — tests against Fernando's site

#### Attack 1
- **Date:** 2026-12-08
- **Target:** https://pizza-service.fernandomesser.click
- **Classification:** Broken Access Control
- **Severity:** 0 — Unsuccessful
- **Description:** Requested GET /api/order without an authorization token. The service returned HTTP 401 with "unauthorized" and no order data.
- **Images:** None captured.
- **Corrections:** None needed based on this result.

#### Attack 2
- **Date:** 2026-12-08
- **Target:** https://pizza-service.fernandomesser.click
- **Classification:** Identification and Authentication Failures
- **Severity:** 0 — Unsuccessful
- **Description:** Requested GET /api/order with an invalid bearer token. The service returned HTTP 401 with "unauthorized" and no order data.
- **Images:** None captured.
- **Corrections:** None needed based on this result.

#### Attack 3
- **Date:** 2026-12-08
- **Target:** https://pizza-service.fernandomesser.click
- **Classification:** Mishandled Exceptions
- **Severity:** 1 — Low
- **Description:** Sent a login request for an unrecognized test email with a password. The service returned HTTP 404 with "unknown user" and a stack trace containing internal file paths and code locations.
- **Images:** None captured.
- **Corrections:** Updated the service error handler to omit stack traces in production and return a generic message for server errors. This change is in `jwt-pizza-service/src/service.js`; deployment and live recheck are still pending.

#### Attack 4
- **Date:** 2026-12-08
- **Target:** https://pizza-service.fernandomesser.click
- **Classification:** Insecure Design — provisional
- **Severity:** 1 — Low, provisional
- **Description:** Sent a login request for the test email without a password. The service returned HTTP 200 with a diner account and a JWT. A previous request for that email with a password returned "unknown user." This may be intended account creation or passwordless behavior; access to another person's account was not demonstrated. The JWT is omitted.
- **Images:** None captured.
- **Corrections:** Updated login validation to require a non-empty email and password, and updated credential verification so a missing password cannot issue a JWT. Unknown email and incorrect password now receive the same HTTP 401 response. Changes are in `jwt-pizza-service/src/routes/authRouter.js` and `jwt-pizza-service/src/database/database.js`; deployment and live recheck are still pending.

#### Attack 5
- **Date:** 2026-12-08
- **Target:** https://pizza.fernandomesser.click
- **Classification:** Security Misconfiguration
- **Severity:** 1 — Low
- **Description:** Inspected the website's response headers. The response did not include the checked headers Strict-Transport-Security, Content-Security-Policy, or X-Content-Type-Options. No exploit impact was demonstrated. The same header request was run twice; it is recorded as one test.
- **Images:** None captured.
- **Corrections:** Added `X-Content-Type-Options: nosniff`, a baseline Content-Security-Policy, and production-only Strict-Transport-Security headers in `jwt-pizza-service/src/service.js`. Deployment and live header recheck are still pending.

### Peer 2: Luke — self attacks against Luke's site

[Luke: Add five self-attack records here using actual results. Include date, target, OWASP classification, severity, description/result, images if any, and corrections for each.]

## Peer attacks

### Peer 1: Fernando Messer's tests against Luke's site

#### Attack 1
- **Date:** 2026-12-08
- **Target:** https://pizza-service.bigbair.com
- **Classification:** Broken Access Control
- **Severity:** 0 — Unsuccessful
- **Description:** Requested GET /api/order without a token. The service returned HTTP 401 with "unauthorized" and no order data.
- **Images:** None captured.
- **Corrections:** None needed based on this result.

#### Attack 2
- **Date:** 2026-12-08
- **Target:** https://pizza-service.bigbair.com
- **Classification:** Identification and Authentication Failures
- **Severity:** 0 — Unsuccessful
- **Description:** Requested GET /api/order with an invalid bearer token. The service returned HTTP 401 with "unauthorized" and no order data.
- **Images:** None captured.
- **Corrections:** None needed based on this result.

#### Attack 3
- **Date:** 2026-12-08
- **Target:** https://pizza-service.bigbair.com
- **Classification:** Mishandled Exceptions
- **Severity:** 1 — Low
- **Description:** Sent a login request for an unrecognized test email with a password. The service returned HTTP 404 with "unknown user" and a stack trace containing internal file paths and code locations. This showed information disclosure; it did not demonstrate a password bypass.
- **Images:** None captured.
- **Corrections:** No correction reported. Recommended: hide stack traces and internal implementation details in production responses.

#### Attack 4
- **Date:** 2026-12-08
- **Target:** https://pizza-service.bigbair.com
- **Classification:** Identification and Authentication Failures
- **Severity:** 0 — Unsuccessful
- **Description:** Sent a login request without a password. The service returned HTTP 400 with "email and password are required."
- **Images:** None captured.
- **Corrections:** None needed based on this result.

#### Attack 5
- **Date:** 2026-12-08
- **Target:** https://pizza.bigbair.com
- **Classification:** Security Misconfiguration
- **Severity:** 1 — Low
- **Description:** Inspected the website's response headers. The response did not include the checked headers Strict-Transport-Security, Content-Security-Policy, or X-Content-Type-Options. No exploit impact was demonstrated. The same header request was run twice; it is recorded as one test.
- **Images:** None captured.
- **Corrections:** No correction reported. Review and configure appropriate security headers.

### Peer 2: Luke's tests against Fernando Messer's site

[Luke: Add five peer-test records here using actual results. Include date, target, OWASP classification, severity, description/result, images if any, and corrections for each.]

## Combined summary of learnings

The tests showed that both services rejected requests to view orders when the request had no token or an invalid token. Both APIs returned stack traces for unknown-user login requests, exposing internal paths and code locations. Fernando's service returned a diner account and JWT after a no-password request; whether this is intended account creation or an authentication flaw needs confirmation. Both websites lacked the security headers checked. No code corrections were reported during these tests. Add Luke's findings and summarize any fixes before finalizing this section.



