# Tagging

Active contributors: Gilad Morad, gilad12-coder (recent local history for `frontend/src/features/tagger/`).

## Purpose

The tagger collects user labels, provides assisted suggestions, and manages tagging sessions that feed classifier optimization (`README.md`, `frontend/src/features/tagger/index.ts`, `backend/core/api/routers/tagging_sessions.py`).

## How it works

`backend/core/service_gateway/tagging.py` contains tagging logic; `backend/core/api/routers/tagger_assist.py` serves assistance, and `backend/core/worker/tagging_job.py` runs automatic tagging work. Session sharing is a separate API path (`backend/core/api/routers/tagging_session_share.py`).

| Key source files | Role |
| --- | --- |
| `frontend/src/features/tagger/components/TaggerView.tsx` | Tagging entry |
| `backend/core/api/routers/tagging_sessions.py` | Session operations |
| `backend/core/api/routers/tagger_assist.py` | Assisted labeling |
| `backend/core/worker/tagging_job.py` | Background tagging |
| `backend/core/api/tagging_session_access.py` | Ownership and roles |

Start with the session route and access checks before changing label or share behavior (`backend/core/api/tests/test_tagging_sessions_router.py`, `backend/core/api/tagging_session_access.py`). See [datasets](features--datasets-and-sharing) and [submission](features--submission).
