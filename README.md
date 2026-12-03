# lab14-observability

Flask app with RED metrics + JSON logs, monitored by Prometheus, Alertmanager, Grafana, Loki and Alloy (Docker Compose, Track B).

## Run
    echo "GRAFANA_PASSWORD=$(openssl rand -hex 12)" > .env
    docker compose up -d --build
    docker compose ps

UIs: Prometheus :9090, Alertmanager :9093, Grafana :3000 (admin / password from `.env`), Alloy :12345.

## Check rules
    docker run --rm -v "$PWD/monitoring:/m" --entrypoint promtool prom/prometheus:v3.16.0 check rules /m/rules.yml

## Chaos
    curl -s -X POST "localhost:8000/chaos?error_rate=0.1"
    curl -s -X POST "localhost:8000/chaos?slow_ms=600"
    curl -s -X POST "localhost:8000/chaos?error_rate=0&slow_ms=0"

Runbooks: `runbooks/`. Dashboard as code: `dashboards/lab14.json`.
