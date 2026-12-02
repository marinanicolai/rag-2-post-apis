```
# Task: Add a 3-state auth check (Kerberos / Token / Failed) to our GET APIs

## Context
Our APIs currently authenticate every request with Kerberos (Negotiate/SPNEGO).
That is slow and redundant when a client calls many endpoints in a row.
Goal: after the client authenticates once with Kerberos, it gets a token. The
remaining ~36 GET APIs should accept that token, so they don't need to do the
Kerberos handshake again. Every request must end up in exactly one of three
auth states, and that state must be visible in the response.

The three states:
1. `KERBEROS` – a valid Kerberos ticket was presented and validated.
2. `TOKEN` – no Kerberos, but a valid token was presented (issued earlier after a successful Kerberos auth).
3. `FAILED` – neither a valid Kerberos ticket nor a valid token. Return 401 with a consistent error body.

## Phase 1 – Investigate (READ ONLY, do not edit any files yet)
Find out and report:
1. The framework/language and where Kerberos auth is wired in (middleware, filter, decorator, attribute, gateway config, etc.).
2. How the authenticated user/principal is passed to the endpoint handlers today.
3. Whether any token mechanism already exists (JWT, session, cookie, API key). If one exists, reuse it instead of inventing a new one.
4. The full list of endpoints, as a table: HTTP method, route, controller/file, current auth mechanism, and whether it's a candidate for token auth. Flag anything that is not a GET or that changes data. Those stay Kerberos-only unless I say otherwise.
5. Which endpoint should be the "first" one that does Kerberos and issues the token. If none fits, propose a dedicated endpoint (e.g. `POST /auth/token`).
6. Existing tests for auth, and how they mock Kerberos.
7. Config/secrets handling: where a signing key and token lifetime should live.

Confirm the count of GET endpoints. I expect about 36; tell me if the real number differs.

## Phase 2 – Proposal (stop and wait for my approval)
Write a short design covering:
- **Auth order:** check Kerberos first → then token → else FAILED. Explain why that order (or a different one) is right for us.
- **Token format:** signed (e.g. JWT/HMAC), short expiry, includes user principal plus issued-at/expiry. It is only accepted on the approved GET endpoints. Never put the Kerberos ticket itself in the token.
- **How the client sends the token:** e.g. `Authorization: Bearer <token>` (or whatever fits our existing conventions).
- **How the auth state appears in the response:** e.g. an `X-Auth-Method: KERBEROS | TOKEN` response header, plus a consistent 401 body such as
  `{ "authStatus": "FAILED", "reason": "...", "message": "..." }`.
  If our responses use a common wrapper/envelope, propose adding an `authStatus` field there instead, and show the before/after shape.
- **Where the change lives:** one shared middleware/filter/decorator, not copy-pasted logic in 36 handlers.
- **Logging:** log the auth method and failure reason. Never log tokens or tickets.
- **Risks:** token theft/replay, expiry, revocation, CORS/credentials, and any endpoint that should NOT get token access.

Do not start implementing until I reply "approved".

## Phase 3 – Implement (after approval)
1. Build the shared auth component that resolves the 3 states and attaches the principal plus `authMethod` to the request context.
2. Add token issuance to the chosen first endpoint (Kerberos required there).
3. Apply the new auth to the approved GET endpoints. Leave non-approved endpoints Kerberos-only.
4. Add the auth status to responses as agreed in Phase 2.
5. Keep handler code changes minimal. Handlers should read the principal the same way they do today.

## Phase 4 – Verify
Add or update tests for each state on a representative endpoint, plus a parameterized test across all approved endpoints:
- Kerberos valid → 200, `KERBEROS`
- Kerberos absent, token valid → 200, `TOKEN`
- Token expired / tampered / wrong signature → 401, `FAILED`
- Nothing presented → 401, `FAILED`
- Token used on a non-approved (Kerberos-only) endpoint → 401

Run the full test suite and the build. Report:
- the final endpoint table, with what changed in each
- files touched
- test results
- anything you were unsure about or left undone
```
