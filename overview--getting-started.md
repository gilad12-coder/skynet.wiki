# Getting started

The documented local stack needs Python 3.11+, Node 22 for the frontend unit runner, PostgreSQL, `uv`, `just`, and a LiteLLM gateway for model calls (`README.md`, `AGENTS.md`, `backend/pyproject.toml`, `frontend/package.json`).

## Setup, as documented

1. Create a PostgreSQL database. Copy `backend/.env.example` to a local `.env` and `frontend/.env.example` to `.env.local`; set database, authentication, and gateway settings without checking secrets into Git (`README.md`, `backend/.env.example`, `frontend/.env.example`).
2. Start the model gateway as described in `README.md` and `deploy/litellm/docker-compose.yml`.
3. Run `just install`, then `just backend` and `just frontend`. The recipes run `backend/main.py` and Next.js on ports 8000 and 3000 (`Justfile`).
4. Consult `/scalar` for the filtered API reference and `/openapi.json` for the full schema (`backend/core/api/app.py`).

Do not infer that a local optimization can run merely because both servers start. Protected setup and runs require configured Vercel credentials and immutable sandbox images (`backend/core/billing/protected_execution.py`, `backend/SANDBOX_RUNTIME.md`).

The backend uses `uv.lock` for development; the frontend uses `frontend/package-lock.json`. Never replace either lock path with an unverified dependency set (`AGENTS.md`, `backend/pyproject.toml`, `frontend/package.json`). For exact validation commands, see [testing](how-to-contribute--testing). This wiki did not install packages or start the stack.
