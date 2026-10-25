# Security boundaries

The frontend signs short-lived backend tokens; the API verifies HS256 issuer, audience, expiry, and signature or resolves a hashed personal token from the database (`frontend/src/shared/lib/auth.ts`, `backend/core/api/auth.py`). Account and share routes apply further owner/role checks (`backend/core/api/routers/account_security.py`, `backend/core/api/dataset_access.py`, `backend/core/api/sharing_access.py`).

Protected execution checks an immutable sandbox image and credentials before admission. The parent retains the budget, model gateway, and sandbox authority, while guest commands run through scoped capabilities (`backend/core/billing/protected_execution.py`, `backend/core/billing/model_gateway.py`, `backend/core/service_gateway/optimization/blackbox/sandbox.py`, `backend/SANDBOX_RUNTIME.md`). `backend/core/billing/credential_safety.py` removes known credential fields from persisted or guest-facing values. External MCP destinations are resolved and pinned, with metadata addresses denied (`backend/core/billing/mcp_broker.py`).

`backend/core/api/rate_limit.py` makes Redis-backed rate checks **fail open** if Redis is absent or unreachable. That is an explicit availability tradeoff, not proof of abuse protection in every deployment. The `LocalSubprocessRuntime` is a test adapter, while managed protected execution requires Vercel (`backend/core/service_gateway/optimization/blackbox/sandbox.py`, `backend/core/billing/protected_execution.py`).

Potential changes at these boundaries require focused threat and failure-case tests. No live sandbox, provider, or secret was inspected for this wiki. See [billing](systems--billing), [MCP](api--mcp-tools), and [agentic readiness](how-to-contribute--agentic-readiness).

Report vulnerabilities privately using `SECURITY.md`. Its disk-cache advisory text differs from the current best-effort cache-disable calls in `backend/main.py` and `backend/core/worker/subprocess_runner.py`; do not infer live cache state from either source alone.
