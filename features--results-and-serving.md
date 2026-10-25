# Results and serving

Active contributors: Gilad Morad, gilad12-coder (recent local history for `frontend/src/features/optimizations/`).

## Purpose

The optimization detail route shows job progress, results, comparisons, and artifacts (`frontend/src/app/optimizations/[id]/page.tsx`, `frontend/src/features/optimizations/index.ts`, `frontend/src/features/trajectory/index.ts`).

## How it works

Backend routes read status, logs, artifacts, and lifecycle state through `backend/core/api/routers/optimizations/`. `backend/core/api/routers/serve.py` serves a completed artifact for inference. `backend/core/service_gateway/optimization/artifacts.py` and `backend/core/models/artifacts.py` define artifact handling. Checkpoints and compatibility checks live in `backend/core/storage/checkpoint_store.py` and `backend/core/worker/checkpoint_compat.py`.

| Key source files | Role |
| --- | --- |
| `frontend/src/features/optimizations/components/OptimizationDetailGate.tsx` | Route detail entry |
| `frontend/src/features/trajectory/components/TrajectoryDrawer.tsx` | Candidate/trajectory views |
| `backend/core/api/routers/optimizations/lifecycle.py` | Pause, cancel, retry, resume |
| `backend/core/api/routers/serve.py` | Inference endpoints |
| `backend/core/worker/checkpoint_compat.py` | Recovery compatibility checks |

The runtime document limits automatic checkpoint recovery to compatible GEPA paths; other engines have no automatic recovery contract (`backend/SANDBOX_RUNTIME.md`). For user-visible stop states, start with the lifecycle router and result models (`backend/core/api/routers/optimizations/lifecycle.py`, `backend/core/models/results.py`). See [worker](applications--worker).
