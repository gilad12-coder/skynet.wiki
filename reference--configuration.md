# Configuration

Backend settings are modeled in `backend/core/config.py`; documented variable names appear in `backend/.env.example`. Frontend Auth.js and runtime API settings are in `frontend/src/shared/lib/auth.ts`, `frontend/src/shared/lib/runtime-env.ts`, and `frontend/.env.example`. This page intentionally includes **names only**, not local values.

| Area | Source settings and behavior |
| --- | --- |
| Storage | `REMOTE_DB_URL` and pool settings in `backend/core/config.py`, used by `backend/core/storage/remote.py`. |
| Models | LiteLLM proxy settings in `backend/core/config.py`; gateway deployment in `deploy/litellm/config.yaml`. |
| Authentication | `BACKEND_AUTH_SECRET` shared by `frontend/src/shared/lib/auth.ts` and `backend/core/api/auth.py`; optional SSO/OAuth in `frontend/.env.example`. |
| Worker | `WORKER_ENABLED`, concurrency, and stale threshold in `backend/core/config.py` and `backend/core/api/app.py`. |
| Protected sandbox | Vercel identity and pinned image settings checked by `backend/core/billing/protected_execution.py`; contract in `backend/SANDBOX_RUNTIME.md`. |
| Rate limiting | Optional `REDIS_URL` selects the shared limiter in `backend/core/api/rate_limit.py`. |
| Frontend API origin | Per-request runtime configuration in `frontend/src/app/layout.tsx` and `frontend/src/shared/lib/runtime-env.ts`. |

Use [getting started](overview--getting-started) for a local setup outline. Never copy `.env` values into documentation.
