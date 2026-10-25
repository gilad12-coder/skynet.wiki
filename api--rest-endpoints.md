# REST endpoints

`backend/core/api/app.py` composes domain router factories. `/openapi.json` retains all registered routes; `/openapi.public.json` feeds a filtered `/scalar` view. Filtered visibility does not remove a route or replace its authentication (`backend/core/api/app.py`, `backend/core/api/auth.py`).

| Family | Representative contracts |
| --- | --- |
| Discovery and submission | `/registry`, `/models`, `/run`, `/grid-search`, and black-box submission in `backend/core/api/routers/registry.py`, `backend/core/api/routers/models.py`, `backend/core/api/routers/submissions.py` |
| Job lifecycle and results | `backend/core/api/routers/optimizations/router.py`, `backend/core/api/routers/optimizations/lifecycle.py`, `backend/core/api/routers/serve.py` |
| Datasets and shares | `backend/core/api/routers/dataset_library.py`, `backend/core/api/routers/dataset_share.py`, `backend/core/api/routers/share.py` |
| Auth and account | `backend/core/api/routers/accounts.py`, `backend/core/api/routers/account_security.py`, `backend/core/api/routers/api_tokens.py` |
| Billing and setup | `backend/core/api/routers/billing.py`, `backend/core/api/routers/execution_budgets.py`, `backend/core/api/routers/wizard_preflight.py` |
| Operations | `/health`, `/queue`, and optional `/metrics` in `backend/core/api/app.py`, `backend/core/api/observability.py` |

The frontend client centralizes bearer auth, error envelopes, cache invalidation, and SSE helpers (`frontend/src/shared/lib/api.ts`). The `backend/core/models/submissions.py` request contract overwrites submitted username with the authenticated identity at the API layer. See [security](security) and [submission](features--submission).

Worked client examples exist in `backend/usage_guide/skynet_client.py` and `backend/usage_guide/01_quickstart.ipynb`. Validate them against `backend/core/models/submissions.py` when request contracts change.
