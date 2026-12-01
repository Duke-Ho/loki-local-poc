# Loki local POC

Grafana Loki running locally with Docker Compose. Grafana Alloy scrapes the
logs of the stack's own containers (Loki, Alloy, Grafana) and a provisioned
Grafana dashboard shows the newest log lines plus a few simple metrics.

See [docs/PLAN.md](docs/PLAN.md) for the design.

## Requirements
- Docker Desktop (or Docker Engine) with Compose v2
- Free ports 3000, 3100, 12345

## Run

```bash
docker compose up -d
```

Then open:

- **Grafana dashboard:** http://localhost:3000 (no login, opens on the "Loki POC: stack logs" dashboard)
- **Loki readiness:** http://localhost:3100/ready
- **Alloy UI (pipeline graph):** http://localhost:12345

Logs appear within a few seconds of startup. Reload Grafana a few times to
generate more log lines.

## Stop

```bash
docker compose down        # keep stored logs
docker compose down -v     # also delete Loki/Grafana data
```

## Layout

```
docker-compose.yml
loki/config.yaml                          # single-binary Loki, filesystem storage, 7d retention
alloy/config.alloy                        # Docker discovery -> labels -> Loki
grafana/provisioning/datasources/loki.yaml
grafana/provisioning/dashboards/dashboards.yaml
grafana/dashboards/loki-self-logs.json    # the dashboard
docs/PLAN.md
```

## Try some queries (Grafana → Explore)

```logql
{job="docker"}                                         # everything
{container="loki"} |= "error"                          # Loki lines containing "error"
{job="docker"} | detected_level="error"                # error-level lines from any container
sum by (container) (count_over_time({job="docker"}[1m]))   # lines per minute per container
```

## Notes
- Alloy mounts `/var/run/docker.sock` read-only, so it sees **every** container
  on your machine, not only this stack. Use the dashboard's *Container* filter, or
  add a `discovery.relabel` rule with `action = "keep"` on `compose_project` to
  restrict it.
- On Windows/macOS with Docker Desktop the socket path above works as is.
- Grafana runs with anonymous admin access. Local use only.
