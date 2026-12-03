```
Order:

1. Prod audit rows: list exactly what was written to prod: table(s), row count,
   time window, the username on the rows (m3mxn08?), and the route that wrote them.
   Draft a short note I can send to the data owner. Don't delete or change any rows.

2. Debug route: read-only first. Is /api/v1/debug/apache-headers registered on prod,
   and who can call it? Then propose a fix (remove it, or dev-only behind a config flag
   plus admin role), on its own branch with a test. Wait for my OK before committing.

3. FastCGI cutover on dev. Before running any write flow, prove that dev's .fcgi
   uses dev's database and dev's code (show me the config and the DB connection it
   resolves to). If anything points at prod, stop and tell me.
   Once confirmed: you have my yes to run the write-flow checks on dev only,
   then the API_ENTRYPOINT change to build:web:dev and the soak. Report results
   before anything moves toward prod.

4. JWT branch (auth.py:289): just the issue description for now. No fix.
```
