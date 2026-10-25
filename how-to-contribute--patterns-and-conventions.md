# Patterns and conventions

Backend domain routers use `create_<domain>_router` factories and closure-based dependencies; `create_app` includes them (`AGENTS.md`, `backend/core/api/app.py`). Frontend routes generally delegate to feature slices with a public `index.ts` (`AGENTS.md`, `frontend/src/app/submit/page.tsx`, `frontend/src/features/submit/index.ts`).

Python modules need module docstrings, top-level imports, Google-style function docstrings, and comments that explain intent rather than restate code (`AGENTS.md`). Pydantic class docstrings affect OpenAPI output, so do not casually add or remove them (`AGENTS.md`, `backend/core/models/blackbox.py`).

UI messages originate in Hebrew and English catalogs, with generated typed catalogs and RTL-aware layout (`CONTRIBUTING.md`, `i18n/locales/ui/he.json`, `i18n/locales/ui/en.json`, `scripts/generate_i18n.py`, `frontend/src/app/layout.tsx`). For Next.js changes, the frontend's local instructions warn that this version requires reading the installed guide before coding (`frontend/AGENTS.md`, `frontend/package.json`).

Run [the relevant checks](how-to-contribute--testing) after changes. See [agentic readiness](how-to-contribute--agentic-readiness) for verified instruction and validation gaps in this checkout.
