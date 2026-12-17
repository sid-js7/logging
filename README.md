# Logging server

Loki (logs) + Prometheus (metrics) + Grafana + Caddy. UI at **https://&lt;SITE_DOMAIN&gt;**.
Every value (domain, private IP, login, retention) comes from `.env`; see `.env.example`.

```
API server (backend + bot + Alloy) ──private network──► this server: Loki :3100       ──┐
                                                                     Prometheus :9090 ──┴─► Grafana ──► Caddy :443
```

- **Logs:** Alloy sends the stdout of every container on the API server to Loki.
- **Metrics:** the backend and bot serve `/metrics` on an internal port
  (`BACKEND_METRICS_PORT` and `BOT_METRICS_PORT` in `deploy/.env`).
  Alloy reads them every 15 s and pushes the numbers to Prometheus.

## Setup

1. **DNS:** create an A record for your Grafana domain (`SITE_DOMAIN`) → this server's **public** IP.
2. **Docker:** `curl -fsSL https://get.docker.com | sh`
3. Copy this folder to `/opt/logging` on the server.
4. `cp .env.example .env` and fill in every value: `LOKI_PRIVATE_IP` (this server's private IP), a
   strong `GRAFANA_ADMIN_PASSWORD`, the domain settings and the retention settings. A missing value
   stops `docker compose` with a message naming it.
5. `docker compose up -d`
6. Open `https://<SITE_DOMAIN>` and log in. The Loki and Prometheus data sources are already
   configured, and the **GraxArena → GraxArena API & bot** dashboard is loaded.

On the API server, `deploy/.env` needs both push addresses:

```
LOKI_PUSH_URL=http://<this-server-private-IP>:3100/loki/api/v1/push
PROMETHEUS_REMOTE_WRITE_URL=http://<this-server-private-IP>:9090/api/v1/write
```

## Firewall (provider cloud firewall — Docker bypasses ufw)

| Port    | Allow from                                          |
| ------- | --------------------------------------------------- |
| 22      | your IP (or anywhere, key-only SSH)                 |
| 80, 443 | anywhere (Caddy needs 80 for the HTTPS certificate) |
| 3100    | API server private IP only (Loki, no login)         |
| 9090    | API server private IP only (Prometheus, no login)   |

## Dashboard

**GraxArena API & bot** (`dashboards/graxarena-api-bot.json`) shows, for the selected time range:

- **Backend API:** total requests, requests per second, 5xx share, p95 response time; requests per
  endpoint and per status code; a table of every endpoint with its requests, 4xx, 5xx and p95.
- **Telegram bot:** updates, failed updates by kind, and a table of actions (`/start`,
  `button:wallet:deposit`, `text`, …).
- **Processes:** CPU, memory and event-loop lag of the backend and bot.

Endpoints are grouped by route pattern (`/api/v1/app/match/:id`), not by real URL. `unmatched` means a
URL that matched no route (404s, scanners). The JSON file is the source: edits made in the Grafana UI
are not saved (use "Save as" for your own copy).

## Useful queries (Grafana → Explore)

Logs (Loki):

```
{container="tournament-backend"} | json
{level="ERROR"}
{container="tournament-backend"} | json | requestId="req_xxx"
{container="tournament-backend"} | json | event="http.request.completed" | responseTimeMs > 1000
```

Metrics (Prometheus):

```
# Requests in the last 24 h, per endpoint
sort_desc(sum by (method, route) (increase(http_requests_total{service="backend"}[24h])))

# Requests per second right now
sum(rate(http_requests_total{service="backend"}[1m]))

# 5xx per endpoint in the last hour
sum by (route) (increase(http_requests_total{service="backend", status_code=~"5.."}[1h]))

# p95 response time per endpoint
histogram_quantile(0.95, sum by (le, route) (rate(http_request_duration_seconds_bucket{service="backend"}[5m])))

# Bot: updates per action in the last 24 h
sort_desc(sum by (action) (increase(telegram_updates_total[24h])))
```

## Operations

- Retention: logs `LOKI_RETENTION_PERIOD`; metrics `PROMETHEUS_RETENTION_TIME` or `PROMETHEUS_RETENTION_SIZE`, whichever
  comes first (all in `.env`; restart the container after changing them).
- Update images: `docker compose pull && docker compose up -d`
- Check Loki is receiving: `curl http://<LOKI_PRIVATE_IP>:3100/ready`
- Check Prometheus is receiving: `curl -s 'http://<LOKI_PRIVATE_IP>:9090/api/v1/query?query=up' ; curl -s 'http://<LOKI_PRIVATE_IP>:9090/api/v1/query?query=count(http_requests_total)'`
