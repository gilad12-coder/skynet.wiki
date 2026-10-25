# Frontend

Active contributors: Gilad Morad, gilad12-coder (recent local history for `frontend/src/`).

## Purpose

Next.js App Router pages expose dashboard, submission, results, datasets, tagging, account, and public-share experiences (`frontend/src/app/layout.tsx`, `frontend/src/app/submit/page.tsx`, `frontend/src/app/datasets/page.tsx`, `frontend/src/app/tagger/page.tsx`).

## Layout and flow

`frontend/src/app/` holds routes, `frontend/src/features/` holds product slices, and `frontend/src/shared/` holds API, types, providers, and UI primitives (`AGENTS.md`, `frontend/src/features/submit/index.ts`, `frontend/src/shared/lib/api.ts`). The root layout resolves auth and locale, injects runtime API configuration, and wraps application providers (`frontend/src/app/layout.tsx`). The API client attaches bearer tokens, retries one 401 after refresh, and provides SSE helpers (`frontend/src/shared/lib/api.ts`).

| Key source files | Role |
| --- | --- |
| `frontend/src/app/layout.tsx` | Request locale, runtime config, auth, and providers |
| `frontend/src/shared/lib/auth.ts` | Auth.js providers and backend token signing |
| `frontend/src/shared/lib/api.ts` | Browser-to-API calls and error handling |
| `frontend/src/features/submit/components/SubmitEntry.tsx` | Recipe picker and wizard selection |
| `frontend/src/features/optimizations/index.ts` | Result feature exports |

Change a route by starting at its `frontend/src/app/` wrapper, then its feature slice. Check the local Next.js instructions in `frontend/AGENTS.md` before implementation. See [features](features) and [localization](systems--localization).
