# Cleanup opportunities

These are source-backed maintenance candidates, not confirmed bugs. Prioritize the specific [agentic-readiness actions](how-to-contribute--agentic-readiness) before cosmetic refactoring.

| Candidate | Evidence and suggested check |
| --- | --- |
| Documentation drift | `README.md` and `AGENTS.md` still describe guides in `docs/`, but this checkout only has `docs/assets/skynet-wordmark.gif`. Update links after deciding where maintained guides live. |
| Branch guidance drift | `CONTRIBUTING.md` names `main`, whereas `CLAUDE.md` names `staging`; resolve one documented workflow before changing the PR procedure. |
| Generated-file churn | `frontend/src/shared/lib/generated/ui-catalog.ts` is the largest tracked code file and appears in 152 local commits since 2026-07-27. Keep changes in source catalogs and use `scripts/generate_i18n.py`; do not treat generated churn as a refactor target. |
| Large authored modules | `backend/core/service_gateway/agents/code.py`, `backend/core/storage/remote.py`, `frontend/src/features/trajectory/components/TrajectoryDrawer.tsx`, and `frontend/src/shared/lib/api.ts` are large. Extract only around a measured change or demonstrated test seam, not merely because of size. |
| Staging source assumptions | `.github/workflows/staging-deploy.yml` defaults to Railway URLs and `backend/core/api/app.py` reads `RAILWAY_GIT_COMMIT_SHA`. Confirm the intended non-production environment before using this as a release signal. |

No dead-code reachability analysis or dependency-freshness audit ran. Do not label a module unused solely from imports in one file. See [numbers](by-the-numbers) for measurement limits and [tooling](how-to-contribute--tooling) for existing checks.
