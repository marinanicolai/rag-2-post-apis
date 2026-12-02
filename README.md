```
While the parity check runs:

1. Read the handler for /api/v1/debug/apache-headers (read only, don't call it). Tell me:
   - what it returns (all headers? which ones? REMOTE_USER?)
   - whether it's limited to dev, admins, or a config flag, or is open
   - whether it's registered on prod
   If it can echo Authorization, Cookie or X-SkillHub-Auth, flag it as a
   security issue and draft a short issue description. Don't fix it yet.

2. For the routes skipped because they need real ids (submissions, merge requests, etc.),
   get ids from their GET list endpoints on dev and add them to the parity check as a
   second pass after the current run. Still GET only, same rules: no bodies stored or
   printed.

3. When it finishes, report: routes compared, matches, mismatches (route + what differed),
   routes still skipped and why.
```
