# Observability

Active contributors: Gilad Morad (recent local history for `backend/core/api/`).

## Purpose

The backend supports request IDs, text or JSON logs, optional log shipping and alerts, Prometheus metrics, and worker queue gauges (`backend/core/api/observability.py`, `backend/core/api/alerts.py`, `backend/core/api/log_shipping.py`).

## How it works

`configure_logging` selects a formatter and handlers; `install_metrics` exposes `/metrics` when its package is installed; a refresher reads queue depth and age from the store (`backend/core/api/observability.py`, `backend/core/storage/remote.py`). The API exposes `/health` and `/queue` separately (`backend/core/api/app.py`). Frontend handled errors can be reported through `frontend/src/shared/lib/report-error.ts` and the API client in `frontend/src/shared/lib/api.ts`.

| Key source files | Role |
| --- | --- |
| `backend/core/api/observability.py` | Logging, request IDs, metrics, sweepers |
| `backend/core/api/alerts.py` | Alert log handling |
| `.github/workflows/uptime.yml` | Scheduled external probe definition |
| `.github/workflows/backup-freshness.yml` | Backup/WAL check definition |

These files show designed probes, not current runtime state. See [monitoring](how-to-monitor) and [agentic readiness](how-to-contribute--agentic-readiness).
