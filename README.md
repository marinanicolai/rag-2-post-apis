```
Agreed: FastCGI first, no token work.

1. Plan the FastCGI rollout following .claude/rules/fastcgi-migration.md:
   - Check that every frontend call works against ai-marketplace.fcgi on dev
     (all GET endpoints plus the main write flows), with Kerberos still required.
   - Show me the VITE_USE_FASTCGI change and the rollout steps before applying them.
2. Cold workers: read the Apache FastCGI config on dev and propose settings that
   keep a minimum number of workers warm. Explain the memory/process trade-off.
   Don't apply them yet.
3. Write down how to repeat these measurements on prod, but don't run anything on prod.
4. Update CLAUDE.md: plain CGI measured at ~2.1 s per request on dev, not 80–150 ms.
5. Don't fix the unreachable JWT branch (auth.py:289) now. Write a short issue
   description I can file separately.

Stop after the plan for 1 and 2 and wait for my go-ahead.
```
