```
AI need the Apache access-log check run on the web servers (fwebprod and the other server
behind the s1/s2 load balancer), not my laptop. Build a job for it.

1. Find the route. Look for an existing way this repo/team runs commands on the web hosts:
   the "arc-server inspect job" you mentioned earlier, Salt from salt1, or a GitLab CI job
   that targets those hosts. Tell me which one you'll use and why, and confirm both hosts
   it will hit (s1 and s2). Don't invent new access or credentials.

2. Find the logs. On each host, locate the access logs (apachectl -S or the CustomLog
   directive). Don't assume /var/log/apache2.

3. The job must be read-only and output only summaries, never raw log lines:
   a. Calls to dev's .fcgi (ai-marketplace-dev/ai-marketplace.fcgi): per distinct user,
      count, first and last timestamp. IPs as counts per user only.
   b. Calls to /api/v1/debug/apache-headers under /ai-marketplace/ (prod, not -dev):
      per call, user, timestamp, status code. If there are none, say "0 calls".
   c. Log range: oldest and newest timestamp available on each host.
   No artifacts kept beyond what's needed. If artifacts are unavoidable, set the shortest
   expiry. Nothing is written into the repo except the job definition.

4. Show me the job definition and the exact commands it will run before anything executes.
   Wait for my "run it". After it runs, summarise the results per host and update the
   audit note: replace "I haven't checked who else called it" with the result and the
   date range covered.
```
