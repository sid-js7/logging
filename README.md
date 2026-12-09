# Logging server

Loki + Grafana + Caddy. UI at **https://log.spdarena.online**.

```
API server (api + Alloy) ──private network──► this server: Loki :3100 ──► Grafana ──► Caddy :443
```

## Setup

1. **DNS:** create an A record `log.spdarena.online` → this server's **public** IP.
2. **Docker:** `curl -fsSL https://get.docker.com | sh`
3. Copy this folder to `/opt/logging` on the server.
4. `cp .env.example .env` and set `LOKI_PRIVATE_IP` (this server's private IP) and a strong `GRAFANA_ADMIN_PASSWORD`.
5. `docker compose up -d`
6. Open https://log.spdarena.online and log in. The Loki data source is already configured.

## Firewall (provider cloud firewall — Docker bypasses ufw)

| Port | Allow from |
|------|-----------|
| 22   | your IP (or anywhere, key-only SSH) |
| 80, 443 | anywhere (Caddy needs 80 for the HTTPS certificate) |
| 3100 | API server private IP only |

## Useful queries (Grafana → Explore)

```
{container="tournament-api"} | json
{level="ERROR"}
{container="tournament-api"} | json | requestId="req_xxx"
{container="tournament-api"} | json | event="http.request.completed" | responseTimeMs > 1000
```

## Operations

- Retention: 14 days (`loki.yml` → `retention_period`).
- Update images: `docker compose pull && docker compose up -d`
- Check Loki is receiving: `curl http://<LOKI_PRIVATE_IP>:3100/ready`
