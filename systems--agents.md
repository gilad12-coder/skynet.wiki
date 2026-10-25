# Product agents

Active contributors: Gilad Morad (recent local history for `backend/core/service_gateway/agents/`).

## Purpose

The generalist assistant drives wizard tools and the code agent helps author signatures and workflow code (`backend/core/service_gateway/agents/generalist.py`, `backend/core/service_gateway/agents/code.py`, `backend/core/api/routers/code_agent.py`).

## How it works

The generalist loads a phased tool roster, calls MCP, and streams events via `backend/core/api/routers/generalist_agent.py`. Its `TrustMode` controls approval for named mutations, while an approval registry coordinates responses across replicas (`backend/core/service_gateway/agents/generalist.py`). The code path has its own interview and serving helpers (`backend/core/service_gateway/agents/code_interview.py`, `backend/core/service_gateway/agents/react_serve.py`). Conversation rows live in `backend/core/storage/models.py`.

| Key source files | Role |
| --- | --- |
| `backend/core/service_gateway/agents/generalist.py` | Tool selection and approval |
| `backend/core/api/routers/generalist_agent.py` | SSE turns and confirmation |
| `backend/core/service_gateway/agents/code.py` | Code-agent behavior |
| `backend/core/api/mcp_mount.py` | MCP projection |
| `frontend/src/features/agent-panel/index.ts` | UI feature boundary |

When adding a tool, inspect both the underlying REST route and its consent mode. See [API tools](api--mcp-tools) and [agentic readiness](how-to-contribute--agentic-readiness).
