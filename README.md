```
Not approved for Phase 3 yet. Answers and changes first:

1. Measure first: yes. On dev, time the same GET endpoint
   (a) with Kerberos via Apache as it is now (curl --negotiate -u : -w timing),
   (b) a trivial endpoint, to isolate CGI start-up cost, and
   (c) if possible the same request under FastCGI.
   Report the numbers. If CGI start-up dominates, recommend FastCGI instead and stop.

2. .htaccess: [I will make the change / <name> owns it]. Draft the exact .htaccess change
   and a dev test plan, but don't apply it.

3. Admin analytics routes: keep Kerberos-only. Agreed.

4. Public endpoints: YES, they must be in TOKEN_ENDPOINTS. Reason: once .htaccess
   lets requests carrying X-SkillHub-Auth skip Kerberos, Apache no longer protects
   those 14 routes, and today the app does no auth on them. Any request with a
   garbage header would read them. So:
   - When REMOTE_USER is absent and X-SkillHub-Auth is present, the app MUST validate
     the token on every route, including PUBLIC_ENDPOINTS. Invalid token → 401 FAILED.
   - The .htaccess bypass applies only to GET (and OPTIONS for CORS preflight if needed).
     All other methods always require Kerberos at Apache.
   - Any non-allowlisted route reached through the bypass → 401.
   Add tests for: garbage header on a public endpoint, valid token on a POST,
   valid token on an admin analytics route. All must fail.

5. Frontend: a request carrying the token won't get a Kerberos challenge, so the web
   client must handle 401 token_expired/token_invalid/token_revoked by calling
   /auth/whoami without the header, storing the new token, and retrying once.
   Include that in the plan.

6. Fix the gap you found: in Kerberos mode the JWT branch (auth.py:289) is never
   reached. Show how the resolver changes so the order is Kerberos → token → FAILED.

Send the measurements and the updated plan (with the .htaccess draft), then wait for "approved".
```
