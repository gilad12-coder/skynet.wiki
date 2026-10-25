# Skynet

Skynet is a web and API platform for optimizing, comparing, and serving LLM programs and other artifacts. The frontend, API, worker, and deployment assets live together in this repository (`README.md`, `AGENTS.md`).

This wiki describes the **local `main` checkout at `208a33ca415859328a5a81f7a7da9b80f0413547`**. At inspection, local `main` was ten commits behind its local `origin/main` tracking ref; no remote history was fetched. `frontend/.vitest/` was an existing untracked directory and was left untouched. These are checkout observations, not a claim about any deployment. The newest commit in this checkout is dated 2026-10-03.

Start with [architecture](overview--architecture), then [getting started](overview--getting-started). For work with coding agents, read [agentic readiness](how-to-contribute--agentic-readiness). For boundaries between source and run-time behavior, see [security](security).

## Product paths

| Need | Starting point |
| --- | --- |
| Submit DSPy or black-box optimization | [Submission](features--submission), `frontend/src/features/submit/components/SubmitEntry.tsx`, `backend/core/api/routers/submissions.py` |
| Review and serve a result | [Results](features--results-and-serving), `backend/core/api/routers/serve.py` |
| Label and reuse data | [Datasets](features--datasets-and-sharing), [Tagging](features--tagging), `backend/core/api/routers/tagging_sessions.py` |
| Connect a data source | [Connectors](systems--connectors), `backend/core/connectors/registry.py` |
| Understand paid execution | [Billing](systems--billing), [Execution](systems--optimization), `backend/SANDBOX_RUNTIME.md` |

The API reference at `/scalar` is a filtered public view; `/openapi.json` retains the broader route inventory (`backend/core/api/app.py`). This wiki documents the checkout and does not verify a running service.
