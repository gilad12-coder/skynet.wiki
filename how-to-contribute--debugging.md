# Debugging

Start at `/health` for API liveness and `/queue` for pending work; the latter infers external-worker health from queue age when the API worker is disabled (`backend/core/api/app.py`). For structured logs and request IDs, inspect `backend/core/api/observability.py`; for worker claim and recovery, inspect `backend/core/worker/engine.py` and `backend/core/storage/remote.py`.

When setup stops before execution, check preflight evidence and budget state, rather than re-running a paid job blindly (`backend/core/api/preflight_execution.py`, `backend/core/storage/preflights.py`, `backend/core/billing/budgets.py`). When a sandbox is unavailable, the protection guard checks Vercel settings and an immutable image (`backend/core/billing/protected_execution.py`). Failed model calls are separated from business-level API errors in `frontend/src/shared/lib/api.ts` and `backend/core/api/errors.py`.

The monitoring files describe configured mechanisms, not a verified live dashboard. See [monitoring](how-to-monitor) and [deployment](deployment).
