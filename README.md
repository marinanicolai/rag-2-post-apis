```
1. Audit note: revise the draft:
   - Subject: "Extra AUTH_SUCCESS rows in prod audit_log from 2 Dec (FastCGI dev testing)". Remove "no action needed".
   - Add: my user row may also have been updated by the 7-day staff enrichment.
   - Add a separate paragraph: dev's .fcgi was running with prod's .env, so prod DB
     credentials and prod jwt_secret were present on the dev server until c764330.
     Ask whether they want these rotated.
   Show me the revised note. Don't send anything.

2. Debug route: run the full test suite on fix/remove-debug-header-route. If green,
   commit and push the branch and open a PR. Also give me a command or query to check
   prod's Apache access logs for any calls to /api/v1/debug/apache-headers since
   2026-04-23. Don't run it against prod yourself.

3. FastCGI: not yet. Give me the exact commands to run on dev's server (readlink for
   the .fcgi worker directory, and how to print the resolved DATABASE_URL host
   without printing the password). I'll run them and paste the output. Then you
   get the yes for the write flows.

4. JWT issue: good as written, I'll file it.

Push docs/fcgi-parity-result.
```
