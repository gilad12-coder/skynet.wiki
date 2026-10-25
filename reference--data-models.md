# Data models

Pydantic contracts define requests and responses; SQLAlchemy ORM models define stored state (`backend/core/models/submissions.py`, `backend/core/models/blackbox.py`, `backend/core/storage/models.py`). Do not assume a frontend type automatically enforces a backend validation rule (`frontend/src/shared/types/api.ts`, `backend/core/models/submissions.py`).

| Entity | Primary source |
| --- | --- |
| DSPy run and grid search | `backend/core/models/submissions.py`, `backend/core/models/optimizations.py` |
| Black-box target, scorer, budget | `backend/core/models/blackbox.py` |
| Workflow graph | `backend/core/models/workflow.py` |
| Job/result and artifact | `backend/core/storage/models.py`, `backend/core/models/results.py`, `backend/core/models/artifacts.py` |
| Budget and ledger | `backend/core/billing/budgets.py`, `backend/core/storage/models.py` |
| Saved datasets and access | `backend/core/storage/dataset_library.py`, `backend/core/api/dataset_access.py` |
| Account and token | `backend/core/storage/models.py`, `backend/core/api/auth.py` |

Schema migrations live in `backend/alembic/versions/342f7449be26_baseline.py` and subsequent revisions, while `backend/core/storage/migrate.py` governs startup ordering. See [persistence](systems--persistence) and [API](api).
