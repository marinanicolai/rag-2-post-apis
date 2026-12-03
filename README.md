```
Back to the original task: the API response must show how the user was authenticated
(KERBEROS, TOKEN, or FAILED). Speed is handled by FastCGI, so this is about the response.

Part A only, on a new branch from main:
1. Fix the resolver in enforce_auth (auth.py) so the order is Kerberos → token → FAILED,
   and the JWT branch (line ~289) is reachable.
2. Add an after_request hook that sets X-Auth-Method: KERBEROS or TOKEN on every
   authenticated response.
3. FAILED returns 401 with {"detail": "...", "authStatus": "FAILED",
   "reason": "no_credentials | token_expired | token_invalid | token_revoked"}.
4. Tokens accepted only on a TOKEN_ENDPOINTS allowlist of GET routes. Admin analytics
   routes stay Kerberos-only. Public endpoints must validate a token if one is sent.
5. Tests for each state: Kerberos → KERBEROS; valid token, no REMOTE_USER → TOKEN;
   expired/tampered/revoked token → 401 FAILED; token on a non-allowlisted or POST
   route → 401.
No .htaccess change. Show me the plan and the list of allowlisted routes before writing code.
```
