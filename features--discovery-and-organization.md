# Discovery and organization

Active contributors: Gilad Morad, gilad12-coder (recent local history for `frontend/src/`).

## Purpose

The dashboard lists and analyzes jobs; Explore supports dataset discovery; folders organize runs (`frontend/src/features/dashboard/index.ts`, `frontend/src/features/explore/index.ts`, `backend/core/api/routers/folders.py`).

## How it works

The dashboard router reads jobs and analytics from the shared store (`backend/core/api/routers/dashboard.py`, `backend/core/api/routers/analytics.py`). Explore depends on dataset and embedding/search paths (`backend/core/api/routers/datasets.py`, `backend/core/service_gateway/embedding_pipeline/`). Sidebar components navigate these views (`frontend/src/features/sidebar/`, `frontend/src/app/(dashboard)/page.tsx`).

| Key source files | Role |
| --- | --- |
| `frontend/src/features/dashboard/components/DashboardView.tsx` | Dashboard entry |
| `frontend/src/features/explore/components/ExploreView.tsx` | Explore entry |
| `backend/core/api/routers/analytics.py` | Job analytics |
| `backend/core/api/routers/folders.py` | Run folders |
| `backend/core/service_gateway/embedding_pipeline/` | Embedding/search maintenance |

Start with the matching router and slice, then consider [persistence](systems--persistence) for query changes. See [datasets](features--datasets-and-sharing).
