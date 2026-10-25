# Testing

Backend unit tests live beside modules, for example `backend/core/api/tests/test_mcp_mount.py`; cross-cutting policy tests include `backend/tests/unit/test_i18n_catalog_boundary.py` (`AGENTS.md`, `backend/pyproject.toml`, `CONTRIBUTING.md`). The local recipe `just test-unit` runs both areas; `just lint-backend` runs Ruff (`Justfile`).

Frontend gates are `npm run typecheck`, `npm run lint`, and `npm run test:unit` from `frontend/`. The unit script uses Node's type-stripping test runner; Node 22 is configured in CI (`frontend/package.json`, `.github/workflows/ci.yml`). Generated-catalog drift can be checked by `just check-i18n` (`Justfile`, `scripts/generate_i18n.py`).

The CI backend job runs `pytest core/`, the PostgreSQL budget test, and one load-gate unit test. It does **not** run the full `backend/tests/unit/` policy suite as a job step; local `just test-unit` does (`.github/workflows/ci.yml`, `Justfile`). The paid LLM integration file requires a live server and credentials and is not a credential-free PR gate (`backend/pyproject.toml`, `backend/tests/test_llm_integration.py`). The separate load harness uses deterministic model services and documents its own limits (`backend/load_tests/README.md`, `.github/workflows/scale-readiness.yml`).

No tests, builds, package installs, or servers ran during this wiki task. For behavior that static reading cannot prove, treat verification as **not run**. See [readiness](how-to-contribute--agentic-readiness) and [debugging](how-to-contribute--debugging).
