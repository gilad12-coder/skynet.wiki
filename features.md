# Features

The frontend's 16 feature directories are accounted for here. Pages group related user flows rather than mirror every thin UI slice (`frontend/src/features/submit/index.ts`, `frontend/src/features/dashboard/index.ts`, `AGENTS.md`).

| Feature entry points | Coverage |
| --- | --- |
| `frontend/src/features/submit/index.ts` | [Submission](features--submission) |
| `frontend/src/features/optimizations/index.ts`, `frontend/src/features/trajectory/index.ts` | [Results and serving](features--results-and-serving) |
| `frontend/src/features/datasets/index.ts`, `frontend/src/features/connectors/index.ts` | [Datasets and sharing](features--datasets-and-sharing) and [connectors](systems--connectors) |
| `frontend/src/features/tagger/index.ts` | [Tagging](features--tagging) |
| `frontend/src/features/agent-panel/index.ts` | [Agent assistance](features--agent-assistance) |
| `frontend/src/features/dashboard/index.ts`, `frontend/src/features/sidebar/index.ts`, `frontend/src/features/explore/index.ts` | [Discovery and organization](features--discovery-and-organization) |
| `frontend/src/features/auth/index.ts`, `frontend/src/features/billing/index.ts`, `frontend/src/features/settings/index.ts`, `frontend/src/features/storage/index.ts` | [Account and usage](features--account-and-usage) |
| `frontend/src/features/tutorial/index.ts`, `frontend/src/features/legal/index.ts` | [Supporting UI](features--supporting-ui) |

Cross-cutting server features include repository optimization (`backend/core/models/blackbox.py`, `backend/core/worker/repo_staging.py`), export and inference (`backend/core/api/routers/serve.py`), sharing (`backend/core/api/routers/share.py`), and account tools (`backend/core/api/routers/account_security.py`). These are covered in the linked pages rather than silently omitted.
