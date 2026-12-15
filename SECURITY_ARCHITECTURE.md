# Security Architecture (baseline from SECURITY.pdf, not yet implemented)
- Passwords: Argon2id (bcrypt or scrypt acceptable), unique salt, benchmarked parameters, rehash on login, short-lived single-use reset tokens, session invalidation on change.
- Authentication: Secure, HttpOnly, SameSite cookies on web; Keychain or Keystore-backed storage on mobile; refresh-token rotation; MFA for privileged roles; anti-enumeration; brute-force protection.
- Authorisation: deny by default, backend enforced, ownership validated, role-permission matrix tested.
- Rate limiting: server-side, per user and per IP, on login, registration, reset, OTP, API, uploads, search, admin.
- Input: server-side validation, parameterised queries, upload restrictions, output encoding, CSP.
- Transport and headers: HTTPS, HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, frame-ancestors, cache control for sensitive responses; strict CORS.
- Secrets: backend only, environment separation, rotation, history scanning, no secrets in frontend bundles.
- Data classification: Public, Internal, Confidential, Restricted, Highly sensitive.
- Testing: SAST, DAST, SCA, secret scanning, API and authorisation tests, penetration test, regression tests. Findings classified CRITICAL to INFORMATIONAL and retested before closure.
