# Agent assistance

Active contributors: Gilad Morad, gilad12-coder (recent local history for `frontend/src/features/agent-panel/`).

## Purpose

The agent panel connects wizard state, streamed tool progress, and approval choices to the generalist backend (`frontend/src/features/agent-panel/index.ts`, `backend/core/api/routers/generalist_agent.py`).

## How it works

The panel exports an approval card, trust toggle, and wizard-state provider (`frontend/src/features/agent-panel/index.ts`). The backend turn endpoint streams SSE events and a separate confirm endpoint resolves owner-bound approvals (`backend/core/api/routers/generalist_agent.py`, `backend/core/service_gateway/agents/generalist.py`). Tool calls use the same authenticated API route definitions projected via MCP (`backend/core/api/mcp_mount.py`).

| Key source files | Role |
| --- | --- |
| `frontend/src/features/agent-panel/components/ApprovalCard.tsx` | Confirmation UI |
| `frontend/src/features/agent-panel/hooks/use-wizard-state.tsx` | Shared wizard state |
| `backend/core/api/routers/generalist_agent.py` | Agent SSE and confirm |
| `backend/core/service_gateway/agents/generalist.py` | Roster and approval rules |

The panel is a product agent UI, not a general permission grant to mutate all endpoints. Review [tool surfaces](api--mcp-tools), [product agents](systems--agents), and [readiness](how-to-contribute--agentic-readiness).
