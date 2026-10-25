# Connectors

Active contributors: Gilad Morad (recent local history for `backend/core/connectors/`).

## Purpose

Connectors link outside data providers to dataset browsing, previews, and imports (`backend/core/api/routers/connectors.py`, `backend/core/connectors/registry.py`). The registry lists cloud storage, databases, GitHub, observability data, and document providers (`backend/core/connectors/registry.py`).

## How it works

The router resolves a provider, uses `ConnectorVault` for account credentials, and saves imported rows through the dataset library's quota-aware path (`backend/core/api/routers/connectors.py`, `backend/core/connectors/vault.py`). Provider modules implement verification, browse, preview, and import contracts (`backend/core/connectors/registry.py`). OAuth flows are confined to configured providers (`backend/core/connectors/oauth.py`, `backend/core/connectors/registry.py`).

| Key source files | Role |
| --- | --- |
| `backend/core/connectors/registry.py` | Provider map and OAuth availability |
| `backend/core/api/routers/connectors.py` | Link, browse, import API |
| `backend/core/connectors/vault.py` | Encrypted account connection storage |
| `backend/core/connectors/transport.py` | Outbound transport helpers |
| `backend/core/connectors/github_repo.py` | Repository source path |

For a new provider, begin with the registry and provider contract, then test the router and credential boundary (`backend/core/connectors/tests/`, `backend/core/api/tests/test_connectors_router.py`). See [datasets](features--datasets-and-sharing) and [security](security).
