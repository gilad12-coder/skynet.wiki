# Supporting UI

Active contributors: Gilad Morad, gilad12-coder (recent local history for `frontend/src/`).

## Purpose

The tutorial, legal pages, and shared shell support the main product flows without defining a separate backend execution path (`frontend/src/features/tutorial/index.ts`, `frontend/src/features/legal/index.ts`, `frontend/src/app/layout.tsx`).

The tutorial provider and overlay mount in the root layout; its demo payloads remain outside the always-mounted export barrel to avoid bundling them on every route (`frontend/src/app/layout.tsx`, `frontend/src/features/tutorial/index.ts`). Public privacy and terms pages live under `frontend/src/app/privacy/page.tsx` and `frontend/src/app/terms/page.tsx`; shared legal components are exported by `frontend/src/features/legal/index.ts`.

| Key source files | Role |
| --- | --- |
| `frontend/src/features/tutorial/index.ts` | Tutorial public API |
| `frontend/src/features/tutorial/components/tutorial-overlay.tsx` | Tour UI |
| `frontend/src/features/legal/index.ts` | Legal view exports |
| `frontend/src/app/layout.tsx` | Shared providers and shell |

For user-facing strings, start with [localization](systems--localization). For primary journeys, see [submission](features--submission) and [discovery](features--discovery-and-organization).
