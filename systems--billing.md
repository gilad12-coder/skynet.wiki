# Billing and budgets

Active contributors: Gilad Morad (recent local history for `backend/core/billing/`).

## Purpose

The billing layer manages wallet funds, protected execution budgets, BYOK provider credentials, metered models, and sandbox usage (`backend/core/billing/service.py`, `backend/core/billing/budgets.py`, `backend/core/billing/model_gateway.py`, `backend/core/billing/vercel_usage.py`).

## How it works

`BudgetService` reserves maximum exposure before dispatch, records actual usage, and settles using account and budget locks (`backend/core/billing/budgets.py`). `ModelGateway` and `backend/core/billing/model_dispatch.py` broker paid model requests. Vaults keep provider and execution credentials outside guest inputs (`backend/core/billing/byok_vault.py`, `backend/core/billing/protected_credentials.py`). Sandbox reservations and reconciliation live in `backend/core/billing/vercel_usage.py` and `backend/core/billing/vercel_reconciliation.py`.

| Key source files | Role |
| --- | --- |
| `backend/core/billing/budgets.py` | Atomic admission and settlement |
| `backend/core/billing/model_gateway.py` | Protected model routing |
| `backend/core/billing/protected_execution.py` | Parent-owned sandbox setup |
| `backend/core/billing/service.py` | Stripe-backed account billing |
| `backend/core/billing/mcp_broker.py` | Scoped tool brokerage |

Any change to paid work needs the focused PostgreSQL budget test specified in `AGENTS.md` and a review of credential and execution boundaries. This wiki ran no financial or model operations. See [security](security) and [testing](how-to-contribute--testing).
