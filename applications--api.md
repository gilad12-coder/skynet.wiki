# API service

Active contributors: Gilad Morad (recent local history for `backend/core/api/`).

## Purpose

`backend/main.py` configures logging and creates the FastAPI app. `backend/core/api/app.py` builds the store, registers domain routers, mounts metrics and MCP, and owns lifespan sweepers and optional in-process worker startup.

## Layout and flow

`backend/core/api/routers/` holds endpoints, `backend/core/models/` holds request/result contracts, and `backend/core/storage/` persists jobs and accounts (`AGENTS.md`, `backend/core/api/app.py`). API authentication verifies frontend session JWTs or account personal tokens (`backend/core/api/auth.py`).

| Key source files | Role |
| --- | --- |
| `backend/main.py` | Uvicorn entry point |
| `backend/core/api/app.py` | App composition, health, queue, Scalar reference |
| `backend/core/api/routers/submissions.py` | Protected submission and preflight |
| `backend/core/api/mcp_mount.py` | Agent-tagged REST-to-MCP projection |
| `backend/core/api/observability.py` | Request IDs, logs, Prometheus metrics |

Start new route work in the appropriate router factory and its adjacent tests, then wire it in `backend/core/api/app.py` (`AGENTS.md`, `backend/core/api/tests/test_submissions_router.py`). See [API surfaces](api) and [security](security).
