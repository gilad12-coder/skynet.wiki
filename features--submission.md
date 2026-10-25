# Submission

Active contributors: Gilad Morad, gilad12-coder (recent local history for `frontend/src/features/submit/`).

## Purpose

The `/submit` route selects a program, Anything, or repository recipe and then opens the matching wizard (`frontend/src/app/submit/page.tsx`, `frontend/src/features/submit/components/SubmitEntry.tsx`).

## How it works

The frontend maintains drafts and budget state in `frontend/src/features/submit/hooks/use-wizard-drafts.tsx` and `frontend/src/features/submit/hooks/use-execution-budget.tsx`. Requests enter `backend/core/api/routers/wizard_preflight.py` and `backend/core/api/routers/submissions.py`. The server checks budget revision and current preflight evidence before queuing protected work (`backend/core/api/routers/submissions.py`, `backend/core/storage/preflights.py`).

| Key source files | Role |
| --- | --- |
| `frontend/src/features/submit/components/SubmitEntry.tsx` | Recipe selection and wizard switch |
| `frontend/src/features/submit/hooks/use-submit-wizard.ts` | Program wizard state |
| `frontend/src/features/submit/hooks/use-blackbox-wizard.ts` | Anything/repository wizard state |
| `backend/core/api/routers/submissions.py` | Run and grid-search submissions |
| `backend/core/models/blackbox.py` | Black-box target and scorer validation |

For repo targets, `backend/core/models/blackbox.py` validates editable paths and commit identity; `backend/core/worker/repo_staging.py` handles later staging and optional publication. Do not use a mock preflight as evidence of paid sandbox readiness (`backend/SANDBOX_RUNTIME.md`). See [optimization](systems--optimization) and [billing](systems--billing).
