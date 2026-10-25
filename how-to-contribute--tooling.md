# Tooling

`Justfile` is the command index for installation, backend/frontend startup, checks, and i18n drift. `backend/pyproject.toml` defines Python dependencies and Ruff/Pytest settings; `backend/uv.lock` is the resolved graph. `frontend/package.json` and `frontend/package-lock.json` define frontend scripts and dependencies.

`scripts/generate_i18n.py` generates typed message assets from `i18n/locales/`; `scripts/i18n_sync.py` manages translations (`AGENTS.md`, `CONTRIBUTING.md`). `backend/load_tests/run_all.py` and `backend/load_tests/README.md` describe load checks; `scripts/airgap_migrate.sh` is a separate air-gap migration path. `.github/workflows/ci.yml` builds the normal validation matrix, while `.github/workflows/scale-readiness.yml` owns the scheduled scale gate.

An independent agent-harness benchmark lives in `benchmarks/agent_bench/README.md`; it uses a simulated world, not production calls. Notebook examples and a Python client live in `backend/usage_guide/skynet_client.py` and `backend/usage_guide/01_quickstart.ipynb`. See [benchmarks](systems--benchmarks).

Do not run `scripts/release.sh` merely to inspect release steps: it fetches and can create a PR (`scripts/release.sh`). Read [development workflow](how-to-contribute--development-workflow) and [deployment](deployment) instead.
