# Runbook: HighErrorRate / HighLatencyP95

## What it means
`HighErrorRate`: more than 2% of `lab14-app` requests return 5xx (and traffic > 0.5 req/s) for 1 minute.
`HighLatencyP95`: p95 latency of the app is above 0.5 s for 1 minute.

## Impact
Users of `/api/orders` get `503 database timeout` or slow responses. Severity: `page` (errors), `ticket` (latency).

## Check, in this order
1. Is it real traffic? Prometheus: `job:http_requests:rate1m`
2. Which route? `sum by (route, status) (rate(http_requests_total{job="lab14-app"}[1m]))`
3. How bad? `job:http_errors:ratio_rate1m` and `job:http_request_duration_seconds:p95_1m`
4. Failing requests in Loki: `{service="lab14-app"} | json | status >= 500`
5. Count by status: `sum by (status) (count_over_time({service="lab14-app"} | json [5m]))`
6. One request: copy `request_id` from a 503 line, then `{service="lab14-app"} |= "<request_id>"`
7. Did something change? `docker compose logs lab14-app | grep "chaos changed"`; any recent deploy / config change?

## Fix
- Bad config/release: roll back to the previous one.
- Lab: `curl -s -X POST "http://localhost:8000/chaos?error_rate=0&slow_ms=0"`
- Wait 1-2 min for `[RESOLVED]` in the webhook output.

## Escalate
If not fixed in 15 min: on-call lead (backend owner), then the team channel.
