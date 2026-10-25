# Glossary

These terms recur across the [architecture](overview--architecture) and [execution](systems--optimization) pages.

| Term | Meaning and source |
| --- | --- |
| DSPy | Structured program optimization through `backend/core/service_gateway/optimization/core.py` and `backend/core/service_gateway/optimization/optimizers.py`. |
| Optimize Anything | Black-box artifact optimization against a scorer, with engines selected in `backend/core/service_gateway/optimization/blackbox/registry.py` and requests modeled in `backend/core/models/blackbox.py`. |
| GEPA | Pinned upstream optimizer used through `backend/core/service_gateway/optimization/blackbox/upstream.py` and the dependency in `backend/pyproject.toml`. |
| Preflight | Durable setup evidence required before protected submission in `backend/core/api/preflight_execution.py`, `backend/core/storage/preflights.py`, and `backend/core/api/routers/submissions.py`. |
| Execution budget | Account-scoped reserved and settled spending authority in `backend/core/billing/budgets.py`. |
| BYOK | User-owned provider credentials kept in the vault and brokered by `backend/core/billing/byok_vault.py` and `backend/core/billing/byok_bridge.py`. |
| Job lease | The PostgreSQL claim and recovery mechanism in `backend/core/storage/remote.py` and `backend/core/worker/engine.py`. |
| Scorer | Python or remote evaluation of a candidate, modeled by `BlackboxScorer` in `backend/core/models/blackbox.py`. |
| Agent-tagged route | A REST route projected to `/mcp` by `backend/core/api/mcp_mount.py`. |
| Locale catalog | Source messages under `i18n/locales/`, generated with `scripts/generate_i18n.py`. |
