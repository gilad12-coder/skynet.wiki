# Development workflow

`CLAUDE.md` says to challenge new features, make the smallest justified version, and skip that gate for bug fixes and requested refactors. `AGENTS.md` defines backend router factories, frontend feature slices, and i18n conventions.

For implementation work, the repository instructions specify a branch and conventional commit, local checks, review of the full diff, then a PR against `staging`; do not push directly to `main` (`CLAUDE.md`). `CONTRIBUTING.md` instead says branch from `main`. Treat this as an **instruction conflict**, not as proof of an active GitHub policy. See [readiness finding R1](how-to-contribute--agentic-readiness).

Database changes need one Alembic head and unique revision IDs; migration ordering runs adopted-database upgrades before `create_all` (`CONTRIBUTING.md`, `backend/core/storage/migrate.py`). For a UI change, use the project-specific evidence and approval requirements in `CLAUDE.md`. This page describes the local files only; it does not perform PR or deployment actions. Review [testing](how-to-contribute--testing) before any PR.
