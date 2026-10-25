# Account and usage

Active contributors: Gilad Morad, gilad12-coder (recent local history for `frontend/src/`).

## Purpose

Auth, settings, wallet/BYOK, and storage views let an account control access, spending, and saved-data limits (`frontend/src/features/auth/index.ts`, `frontend/src/features/settings/index.ts`, `frontend/src/features/billing/index.ts`, `frontend/src/features/storage/index.ts`).

## How it works

Auth.js handles frontend login while the backend validates bearer tokens and account operations (`frontend/src/shared/lib/auth.ts`, `backend/core/api/auth.py`, `backend/core/api/routers/accounts.py`). Security endpoints include second factor and passkeys (`backend/core/api/routers/account_security.py`). Billing and execution-budget routes use the protected billing layer (`backend/core/api/routers/billing.py`, `backend/core/api/routers/execution_budgets.py`). Storage views read usage and quota APIs (`backend/core/api/routers/usage.py`, `backend/core/storage/usage.py`).

| Key source files | Role |
| --- | --- |
| `frontend/src/shared/lib/auth.ts` | Auth providers and session token |
| `backend/core/api/routers/account_security.py` | 2FA/passkey API |
| `frontend/src/features/billing/index.ts` | Wallet and BYOK UI exports |
| `frontend/src/features/storage/index.ts` | Storage meter and quota UI |
| `backend/core/api/routers/api_tokens.py` | Personal token rotation |

Never use a frontend UI gate as a substitute for backend authorization (`backend/core/api/auth.py`). See [billing](systems--billing), [security](security), and [configuration](reference--configuration).
