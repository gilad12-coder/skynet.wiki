# Persistence

Active contributors: Gilad Morad (recent local history for `backend/core/storage/`).

## Purpose

PostgreSQL stores jobs, accounts, datasets, budgets, shares, and checkpoints (`AGENTS.md`, `backend/core/storage/models.py`, `backend/core/storage/remote.py`). SQLite appears as a limited test seam, not the authoritative deployment store (`backend/core/storage/migrate.py`).

## How it works

`RemoteDBJobStore` in `backend/core/storage/remote.py` persists and claims work; `backend/core/storage/checkpoint_store.py` persists recovery artifacts. Alembic revisions live in `backend/alembic/versions/`. `backend/core/storage/migrate.py` upgrades adopted databases before `create_all` and stamps new databases afterward, under a schema lock (`backend/core/storage/schema_lock.py`).

| Key source files | Role |
| --- | --- |
| `backend/core/storage/models.py` | ORM tables |
| `backend/core/storage/remote.py` | PostgreSQL job store |
| `backend/core/storage/checkpoint_store.py` | GEPA checkpoint storage |
| `backend/core/storage/dataset_library.py` | Saved dataset persistence |
| `backend/core/storage/migrate.py` | Migration/bootstrap ordering |

For schema work, follow the one-head and unique-ID instructions in `CONTRIBUTING.md`. For job-state changes, check [worker](applications--worker) and [billing](systems--billing) for atomicity boundaries.
