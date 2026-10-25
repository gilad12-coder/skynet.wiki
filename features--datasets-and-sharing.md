# Datasets and sharing

Active contributors: Gilad Morad (recent local history for `frontend/src/features/datasets/`).

## Purpose

The dataset library provides browsing, editing, sharing, and by-reference input to the wizard and tagger (`frontend/src/features/datasets/index.ts`, `frontend/src/app/datasets/page.tsx`, `backend/core/api/routers/dataset_library.py`).

## How it works

`backend/core/storage/dataset_library.py` stores saved datasets and blobs. Dataset and share routers enforce access and storage limits (`backend/core/api/routers/dataset_library.py`, `backend/core/api/routers/dataset_share.py`, `backend/core/api/dataset_access.py`). The import flow reuses quota-aware saving (`backend/core/api/routers/connectors.py`). Folder sharing and optimization sharing are distinct paths (`backend/core/api/routers/folders.py`, `backend/core/api/routers/share.py`).

| Key source files | Role |
| --- | --- |
| `frontend/src/features/datasets/components/DatasetsView.tsx` | Library entry |
| `frontend/src/features/datasets/components/DatasetEditorView.tsx` | Editor entry |
| `backend/core/api/routers/dataset_library.py` | Save and list contracts |
| `backend/core/api/routers/dataset_share.py` | Dataset grants |
| `backend/core/api/dataset_access.py` | Dataset role checks |

Change sharing with ownership and access tests (`backend/core/api/tests/test_dataset_share_router.py`, `backend/core/api/tests/test_grant_access.py`). For source linking, see [connectors](systems--connectors). For saved-data shape, see [data models](reference--data-models).
