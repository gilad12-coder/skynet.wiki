# Worker

Active contributors: Gilad Morad (recent local history for `backend/core/worker/`).

## Purpose

`backend/worker_main.py` runs job execution as a service without loading FastAPI. Alternatively, the API can start its in-process worker (`backend/core/api/app.py`).

## How it works

`backend/core/worker/engine.py` claims pending jobs through the shared store, monitors leases, and dispatches optimization work. `backend/core/storage/remote.py` owns PostgreSQL state and claims; `backend/core/worker/vercel_dspy.py` and `backend/core/service_gateway/optimization/blackbox/runner.py` handle execution families. The standalone process starts queue and orphan sweepers (`backend/worker_main.py`, `backend/core/api/observability.py`).

| Key source files | Role |
| --- | --- |
| `backend/worker_main.py` | Standalone lifecycle |
| `backend/core/worker/engine.py` | Job claims, orchestration, accounting |
| `backend/core/worker/checkpoint_compat.py` | Resume compatibility |
| `backend/core/worker/vercel_dspy.py` | Protected DSPy dispatch |
| `backend/core/worker/repo_staging.py` | Repository-target setup and publication |

When changing dispatch, inspect budget reservations and the sandbox boundary before editing the worker (`backend/core/billing/budgets.py`, `backend/core/billing/protected_execution.py`). See [optimization](systems--optimization) and [security](security).
