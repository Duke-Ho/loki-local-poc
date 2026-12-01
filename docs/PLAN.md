# Plan: local Grafana Loki POC

## Goal
Run Grafana Loki on a laptop with Docker Compose. The stack collects its **own**
container logs and shows them in a Grafana dashboard with the newest log lines
and a few simple metrics. No external services, one command to start.

## Architecture

```
 Docker engine ──(docker.sock)──▶ Grafana Alloy ──push──▶ Loki ◀──query── Grafana
   ▲  loki / alloy / grafana                                      (dashboard)
   └─ container stdout/stderr
```

| Component | Role | Port |
|---|---|---|
| Loki 3.6 (single binary, filesystem storage) | Stores and indexes logs | 3100 |
| Grafana Alloy 1.12 | Discovers containers via the Docker socket, tails logs, adds labels, pushes to Loki | 12345 (UI) |
| Grafana 12.3 | Pre-provisioned Loki datasource + dashboard, anonymous admin | 3000 |

Alloy is used instead of Promtail because Promtail is deprecated in favour of Alloy.

## Labels
`job="docker"`, `container`, `service` (compose service), `compose_project`, `stream` (stdout/stderr).
Loki's `discover_log_levels` adds `detected_level` (error, warn, info, ...) to each line.

## Dashboard: "Loki POC: stack logs"
1. Stat tiles: total log lines, errors, warnings, number of containers sending logs.
2. Log volume by container over time (stacked bars).
3. Log levels over time.
4. Log lines per container (bar gauge).
5. Newest log lines (logs panel, newest first), filterable by container and a regex search box.

Auto-refresh 10s, default range last 15 minutes.

## Milestones
1. ✅ Compose stack with Loki, Alloy, Grafana; configs in the repo.
2. ✅ Provisioned datasource + dashboard; verified end to end with `docker compose up`.
3. Next ideas (optional): add a demo log generator service, Loki alert rules
   (e.g. error rate), retention tuning, scrape host log files (`/var/log`).

## Out of scope
Auth, TLS, multi-node Loki, object storage, production hardening.
