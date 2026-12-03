```
READ ONLY. No sudo, no changes, don't print secrets, don't read access logs.

The GitLab runner for ai-marketplace runs in this salt1 environment, but /etc/gitlab-runner
is absent. Find out:
1. Where the runner is installed and running: process (ps aux | grep -i gitlab-runner),
   its config file location (e.g. ~/.gitlab-runner/config.toml under the service account
   m80ai), container, or systemd user service. Report the runner name, tags and executor.
   Don't print tokens.
2. Which user it runs as.
3. Can that user reach other hosts? Check for SSH config or known_hosts entries
   (host names only, no keys), and whether the salt command is available to it
   (which salt, salt-ssh).
4. If it can reach other hosts, list them, and say whether any look like web servers
   behind fwebprod.

Return a short list of answers, each with the command you used. Mark anything
unconfirmed as "unknown".
```
```
Final steps. Read only unless I say otherwise.

1. Deploy jobs: in .gitlab-ci.yml and .gitlab-ci/deploy-*.yml, do any jobs ssh to other
   hosts or run salt commands against web servers? Show the lines.
2. Server-side findings are below. Combine them with step 1 and tell me plainly:
   can a CI job reach the backend Apache logs, yes or no?
   - If yes: show how you'd change inspect:weblogs to target both backends.
     Don't push or run it.
   - If no: pull the log script out into a standalone read-only script the server owner
     can run on each backend (hostname first, summary output only), and give me the
     commands to delete chore/inspect-weblogs-once locally.
3. Update the audit note: logs NOT yet checked. Ask the server owner to identify the
   backends behind fwebprod (s1/s2) and run the script on both. Keep the credentials
   paragraph. Show me the final note. Don't send anything.

Server-side findings:
[paste the server Claude's answer here]
```
