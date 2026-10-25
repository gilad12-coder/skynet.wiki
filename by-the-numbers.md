# By the numbers

Data collected on **2026-10-25** from the tracked files and local Git history reachable from `208a33ca415859328a5a81f7a7da9b80f0413547`. These are checkout measurements, not live-service measurements. Classification uses paths and extensions; line counts include blanks, comments, tests, and generated files (`backend/pyproject.toml`, `frontend/package.json`, `frontend/src/shared/lib/generated/ui-catalog.ts`).

## Size

The tracked checkout contains 1,041 source-classified files, 360 test-classified files, 45 config-classified files, and 174 other files. Extensions overlap the path classes: tests and generated code also contribute to the language totals (`backend/core/api/tests/test_submissions_router.py`, `frontend/src/shared/lib/generated/ui-catalog.ts`).

```mermaid
xychart-beta
  title "Tracked lines by main code extension"
  x-axis ["Python", "TypeScript", "TSX"]
  y-axis "Lines" 0 --> 220000
  bar [214864, 121739, 88581]
```

The remaining counted extensions have 1,529 CSS, 618 shell, 297 JavaScript, and 290 MJS lines. The 16 directories under `frontend/src/features/` represent feature slices; `backend/core/` has 11 source-area directories, excluding cache folders (`AGENTS.md`, `frontend/src/features/submit/index.ts`, `backend/core/api/app.py`).

Of 427,918 counted code-extension lines, 85,696 are in test paths, 79,514 in generated/catalog paths, and 262,708 in other source paths. The ratio of test-path lines to other non-generated source lines is about 0.33. This is a size ratio, **not test coverage** (`backend/core/api/tests/test_submissions_router.py`, `frontend/src/shared/lib/generated/ui-catalog.ts`, `backend/core/i18n_keys.py`).

## Activity

For commits reachable from local HEAD since 2026-07-27, month buckets contain 20 commits in July, 201 in August, 133 in September, and 24 in October. In that 378-commit window, 17 commit messages include a bot co-author trailer, about 4.5%. This is a lower bound for tool-assisted work; attribution absent from commit text is not counted. The most frequently touched files in this local 90-day history include `frontend/src/shared/lib/generated/ui-catalog.ts` (152 commits), `frontend/src/shared/lib/api.ts` (45), and `backend/core/config.py` (35). Generated-file churn should not be mistaken for manually edited complexity (`scripts/generate_i18n.py`, `frontend/src/shared/lib/api.ts`, `backend/core/config.py`).

## Complexity signals

Average lines per non-test Python/TypeScript/TSX file: API routers 484 across 54 files, billing 340 across 37, worker 363 across 16, storage 724 across 11, black-box optimizer 454 across 33, submission feature 268 across 88, and result feature 289 across 54. The largest tracked file is the generated `frontend/src/shared/lib/generated/ui-catalog.ts` (73,802 lines); large authored files include `backend/core/service_gateway/agents/code.py` (3,854) and `frontend/src/features/trajectory/components/TrajectoryDrawer.tsx` (3,725). These are line counts, not cyclomatic complexity. Deepest import chains and exported-symbol counts were **not measured**; no static dependency graph was run (`backend/core/service_gateway/agents/code.py`, `frontend/src/features/trajectory/components/TrajectoryDrawer.tsx`).

See [maintenance signals](cleanup-opportunities) and [project history](lore).
