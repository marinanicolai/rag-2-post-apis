```
export DATABASE_URL="$(grep -E '^DATABASE_URL=' /ai/www/cgi-bin/ai-marketplace-dev/.env | head -1 | cut -d= -f2-)"
DATABASE_URL="${DATABASE_URL%\"}"; DATABASE_URL="${DATABASE_URL#\"}"; export DATABASE_URL
PGOPTIONS='-c default_transaction_read_only=on' psql "$DATABASE_URL"
```
```
SELECT count(*) FROM ai_marketplace.users;
```
```
SELECT date_trunc('hour', created_at) AS hour,
       count(*) AS n,
       min(created_at) AS first_row,
       max(created_at) AS last_row
FROM ai_marketplace.audit_log
WHERE event_type = 'AUTH_SUCCESS'
  AND actor_id = (SELECT id FROM ai_marketplace.users WHERE username = 'm3mxn08')
  AND created_at >= '2026-12-02 00:00:00+00'
  AND created_at <  '2026-12-04 00:00:00+00'
  AND metadata->>'user_agent' LIKE 'curl/%'
GROUP BY 1 ORDER BY 1;
```
