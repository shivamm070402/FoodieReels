# 8. Security and VAPT Plan

## Threat model
Assets: account credentials, personal addresses, order history, payment state, restaurant data, delivery location, media and admin actions.

Trust boundaries: browser/mobile client, API, database, Redis, workers, object storage, payment provider, maps/email providers.

## Core controls
- HTTPS everywhere; secure headers and appropriate CORS policy
- Argon2id or bcrypt password hashing
- Short-lived access tokens and refresh-token rotation/revocation
- Secure, HttpOnly, SameSite cookies when using cookie sessions
- RBAC plus per-resource ownership checks (prevent BOLA/IDOR)
- Pydantic validation and parameterized SQL/ORM queries
- CSRF protection for cookie-authenticated state-changing requests
- Output encoding and safe rendering for user-generated content
- Rate limits for login, OTP, search, upload and checkout
- Secret manager/environment secrets; never commit `.env`
- Least-privilege DB, storage and cloud IAM permissions
- Signed webhook verification and event deduplication
- File upload limits, content validation, malware scanning where feasible
- Audit logs for admin, refund and role changes
- Dependency scanning, patching, backups and restore tests

## VAPT test matrix
| Area | Test examples |
|---|---|
| Authentication | Weak reset flow, token expiry, refresh reuse |
| Authorization | Customer reads another user's order; owner edits another restaurant |
| Injection | Search, captions, filters and IDs |
| XSS | Stored caption/review payloads |
| CSRF | Cookie-authenticated sensitive requests |
| SSRF | User-controlled URL fetch functionality, if any |
| Upload | MIME spoofing, oversized files, malformed media |
| Payments | Forged browser success, altered amount, replayed webhook |
| Business logic | Duplicate checkout, negative quantity, invalid cancellation |
| WebSockets | Unauthorized subscription and token expiry |
| Privacy | Cross-user address/location leakage |
| Abuse | Brute force, scraping and resource exhaustion |

## Tools
- Burp Suite Community or Professional
- OWASP ZAP
- Postman
- pytest and HTTPX
- Playwright
- Ruff, ESLint and dependency scanners

## Evidence and reporting
For each finding: title, severity, affected endpoint, prerequisites, safe reproduction steps, impact, evidence with secrets/PII redacted, remediation and retest result.

Only test your own app or systems with explicit authorization. Use synthetic users and sandbox payment accounts.
