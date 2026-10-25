# Localization

Active contributors: Gilad Morad, gilad12-coder (recent local history for `i18n/`).

## Purpose

Catalog sources under `i18n/locales/` feed generated backend and frontend messages; Hebrew is the base catalog, English is maintained alongside it (`AGENTS.md`, `CONTRIBUTING.md`, `scripts/generate_i18n.py`).

## How it works

The frontend layout chooses a locale from a cookie or request headers and sets text direction (`frontend/src/app/layout.tsx`, `frontend/src/shared/lib/locale.ts`). Backend message lookup is in `backend/core/i18n.py`, with generated keys in `backend/core/i18n_keys.py`. Source schema and terminology live in `i18n/schema.json` and `i18n/glossary.yml`.

| Key source files | Role |
| --- | --- |
| `i18n/locales/ui/he.json` | Base UI messages |
| `i18n/locales/ui/en.json` | English UI messages |
| `scripts/generate_i18n.py` | Generated-catalog builder/checker |
| `frontend/src/shared/lib/messages.server.ts` | Request catalog resolution |

Change source keys in both base and English files, regenerate, and check drift with `just check-i18n` (`CONTRIBUTING.md`, `Justfile`). See [frontend](applications--frontend).
