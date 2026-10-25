# Dependencies

The backend uses `uv` resolution (`backend/pyproject.toml`, `backend/uv.lock`) and a compiled pip/Docker path (`backend/requirements.txt`, `backend/Dockerfile`). The frontend uses npm (`frontend/package.json`, `frontend/package-lock.json`). The gateway has its own dependency and container inputs (`deploy/litellm/requirements.txt`, `deploy/litellm/Dockerfile`).

| Dependency family | Why it appears in the checkout |
| --- | --- |
| FastAPI, Pydantic, SQLAlchemy, Alembic | API, contracts, and persistence (`backend/pyproject.toml`, `backend/core/api/app.py`, `backend/core/storage/models.py`). |
| DSPy and pinned GEPA source | Program and black-box optimization (`backend/pyproject.toml`, `backend/core/service_gateway/optimization/blackbox/upstream.py`). |
| Vercel Sandbox | Managed workload execution (`backend/pyproject.toml`, `backend/core/service_gateway/optimization/blackbox/sandbox.py`). |
| LiteLLM, Stripe, Redis | Model gateway, optional billing, optional throttling (`backend/pyproject.toml`, `backend/core/billing/service.py`, `backend/core/api/rate_limit.py`). |
| Next.js, React, Auth.js | Web runtime and authentication (`frontend/package.json`, `frontend/src/shared/lib/auth.ts`). |

`backend/pyproject.toml` declares 31 runtime dependency entries and optional groups for dev, load, training, and render. `.github/workflows/ci.yml` checks lock/export consistency and builds the pip image path. This wiki did not resolve, download, or audit dependency freshness. See [tooling](how-to-contribute--tooling).
