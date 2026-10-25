# Monitoring

Source-level observability spans API health, queue state, logs, metrics, scheduled uptime checks, and backup freshness (`backend/core/api/app.py`, `backend/core/api/observability.py`, `.github/workflows/uptime.yml`, `.github/workflows/backup-freshness.yml`).

| Signal | Source and interpretation |
| --- | --- |
| `/health` | `backend/core/api/app.py`: worker thread checks apply when the in-process worker is enabled. |
| `/queue` | `backend/core/api/app.py`: local worker counts or inferred external-worker liveness based on pending age. |
| `/metrics` | `backend/core/api/observability.py`: instrumented HTTP metrics and queue gauges when optional packages are installed. |
| Logs and alerts | `backend/core/api/observability.py`, `backend/core/api/alerts.py`, `backend/core/api/log_shipping.py`: request ID, pod context, optional forwarding. |
| External checks | `.github/workflows/uptime.yml`, `.github/workflows/backup-freshness.yml`: scheduled probes; the backup check skips when its secrets are unset. |
| Load and SLOs | `backend/load_tests/README.md`, `.github/workflows/scale-readiness.yml`: scheduled deterministic 200-user harness, not proof of live provider quota. |

No dashboard URL, current alert state, or production health was verified. Start operational diagnosis with [debugging](how-to-contribute--debugging). For the health/commit field caveat, see [agentic readiness](how-to-contribute--agentic-readiness).
