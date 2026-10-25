# MCP tools

`backend/core/api/mcp_mount.py` maps only REST routes tagged `agent` to FastMCP tools at `/mcp`. It forwards the bearer header into the inner API call. The normal REST routes remain available independently (`backend/core/api/mcp_mount.py`, `backend/core/api/app.py`).

Tool annotations mark GET-style calls read-only and DELETE calls destructive; POST, PUT, and PATCH default to mutating but not destructive. A route can override this hint through `x-mcp-annotations` (`backend/core/api/mcp_mount.py`, `backend/core/api/tests/test_mcp_mount.py`). **Hints describe effects; they are not an approval or authorization check.**

The generalist agent chooses phased tools and gates named mutations by trust mode. The default is `ask`; `auto_safe` relaxes safe mutations and `yolo` bypasses its approval check (`backend/core/service_gateway/agents/generalist.py`, `backend/core/api/routers/generalist_agent.py`). Separately, the external MCP broker pins allowed network destinations, filters the selected roster, and checks admission before forwarding (`backend/core/billing/mcp_broker.py`).

Before exposing a new endpoint as a tool, confirm the HTTP authorization, side effect, annotation, and agent approval path (`backend/core/api/auth.py`, `backend/core/api/mcp_mount.py`, `backend/core/service_gateway/agents/generalist.py`). See [agentic readiness](how-to-contribute--agentic-readiness).
