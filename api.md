# API

FastAPI domain routers provide the REST interface; selected agent-tagged routes also appear as MCP tools (`backend/core/api/app.py`, `backend/core/api/mcp_mount.py`). The public Scalar view is a subset of the full OpenAPI schema (`backend/core/api/app.py`).

Read [REST endpoints](api--rest-endpoints) for route families and [MCP tools](api--mcp-tools) for tool projection and consent. For the actual contracts, use models in `backend/core/models/submissions.py` and `backend/core/models/blackbox.py`, not examples alone.
