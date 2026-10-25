# Lore

This history uses commit dates from the local ancestry of `208a33ca415859328a5a81f7a7da9b80f0413547` and source paths that still exist. It does not include later commits or infer why a change happened when the commit does not say (`README.md`, `AGENTS.md`).

## Eras

| Period | Evidence in local history and surviving code |
| --- | --- |
| Dec 2025–Feb 2026 | The initial “DSPy as a Service” commit is dated 2025-12-30 (`f20bbde7`). A 2025-12-31 commit says Celery/Redis were replaced by a threaded worker (`36d442a0`); the present worker and PostgreSQL store are in `backend/core/worker/engine.py` and `backend/core/storage/remote.py`. Grid search and tagging appear in 2026-02-25 commits (`c253a333`, `ea6024d4`) and remain in `backend/core/api/routers/submissions.py` and `backend/core/api/routers/tagging_sessions.py`. |
| Apr–Jul 2026 | April commits extracted submission and API router code (`1f90b83b`, `de3d0411`); the present structure is in `frontend/src/features/submit/index.ts` and `backend/core/api/app.py`. Dataset and tagging work continued through July (`frontend/src/features/datasets/index.ts`, `frontend/src/features/tagger/index.ts`). |
| Aug–Sep 2026 | Black-box optimization gained a wizard (`42bd4f5a`, 2026-08-27) and later protected execution and engine variants (`backend/core/service_gateway/optimization/blackbox/registry.py`, `backend/SANDBOX_RUNTIME.md`). September billing commits renamed credits to dollar cents (`269c3e4d`, 2026-09-27; `backend/alembic/versions/d4f6a8c0e2b4_rename_credits_to_cents.py`). |
| Oct 2026 through this HEAD | October 3 commits added repository targets and optional draft PR publication (`cefe1d86` through `618a1c28`); the present paths are `backend/core/models/blackbox.py`, `backend/core/worker/repo_staging.py`, and `frontend/src/features/submit/components/SubmitEntry.tsx`. The same day's HEAD added a staging-deploy workflow (`.github/workflows/staging-deploy.yml`). |

The worker, grid search, and tagging are long-standing paths from the first two months of history; this statement concerns feature ancestry, not unchanged lines (`backend/core/worker/engine.py`, `backend/core/api/routers/submissions.py`, `backend/core/api/routers/tagging_sessions.py`).

## Replacements and removals

The local commit record identifies Celery/Redis removal in December 2025 (`36d442a0`); Redis later returned as an *optional rate limiter*, not as the job queue (`backend/core/api/rate_limit.py`, `backend/core/storage/remote.py`). A September 28 commit removed agent memory (`930d929e`); the drop migration survives in `backend/alembic/versions/d248adf3b659_drop_agent_memory_tables.py`. An October 3 commit removed guides from `docs/` (`58135b24`); `docs/assets/` remains and some older documentation links still mention guides (`README.md`, `AGENTS.md`). These are historical observations, not deployment state.

See [architecture](overview--architecture) and [agentic readiness](how-to-contribute--agentic-readiness).
