# Architecture

The Next.js application sends authenticated requests to FastAPI. The API records work in PostgreSQL, and a worker claims jobs and brokers protected sandbox execution (`frontend/src/shared/lib/api.ts`, `backend/core/api/app.py`, `backend/core/storage/remote.py`, `backend/core/worker/engine.py`, `backend/core/billing/protected_execution.py`).

```mermaid
graph LR
  UI[Next.js frontend] -->|bearer REST and SSE| API[FastAPI routers]
  API -->|rows and events| DB[(PostgreSQL)]
  Worker[worker] -->|claim and persist| DB
  Worker -->|budget admission| Billing[billing gateway]
  Worker -->|scoped commands| Box[Vercel sandbox]
  Box -->|metered model mailbox| Billing
  Billing -->|model calls| Proxy[LiteLLM and providers]
```

The in-process worker is optional. `WORKER_ENABLED=0` lets `backend/worker_main.py` run a separate worker against the same store (`backend/core/api/app.py`, `backend/worker_main.py`). Protected jobs use a parent-owned sandbox, with sandbox commands and model calls brokered across distinct boundaries (`backend/core/service_gateway/optimization/blackbox/sandbox.py`, `backend/core/billing/protected_execution.py`).

## Code boundaries

| Boundary | Where to start |
| --- | --- |
| Web pages and feature slices | `frontend/src/app/layout.tsx`, `frontend/src/features/submit/index.ts`, `frontend/src/shared/lib/api.ts` |
| API app and domain routers | `backend/core/api/app.py`, `backend/core/api/routers/submissions.py` |
| Models and durable state | `backend/core/models/submissions.py`, `backend/core/storage/models.py`, `backend/core/storage/remote.py` |
| Orchestration and optimization | `backend/core/worker/engine.py`, `backend/core/service_gateway/optimization/core.py`, `backend/core/service_gateway/optimization/blackbox/runner.py` |
| Spend and credentials | `backend/core/billing/budgets.py`, `backend/core/billing/protected_credentials.py` |
| Deployment | `deploy/helm/skynet/values.yaml`, `backend/Dockerfile`, `frontend/Dockerfile` |

Tracked Python files total 214,864 lines, TypeScript 121,739, and TSX 88,581, including tests and generated code. See [measurement method](by-the-numbers). The control and execution boundaries are explained in [security](security).
