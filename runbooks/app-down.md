# Runbook: AppDown

## What it means
No `lab14-app` target is UP (`up == 0`) or the `up` series is missing (`absent(...)`) for 30 s.

## Impact
Total outage of the app. Severity: `page`. Inhibits `HighErrorRate` and `HighLatencyP95`.

## Check, in this order
1. Prometheus -> Status -> Target health: error text of the target.
2. `docker compose ps`: is `lab14-app` Up?
3. `docker compose logs --tail=50 lab14-app`: crash, traceback, OOM?
4. `curl -si localhost:8000/healthz`
5. Loki: `{service="lab14-app"} | json | level="ERROR"`: last lines before it died.

## Fix
- `docker compose start lab14-app` (or `docker compose up -d lab14-app`)
- Confirm `up{job="lab14-app"} == 1`, then `[RESOLVED] AppDown` in the webhook output.

## Escalate
If it won't start or crashes again within 10 min: on-call lead, attach the logs from step 3.
