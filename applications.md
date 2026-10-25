# Applications

The checkout ships a Next.js frontend, a FastAPI API, and a separately runnable worker (`frontend/package.json`, `backend/main.py`, `backend/worker_main.py`). A local gateway and Helm chart provide supporting deployment components (`deploy/litellm/docker-compose.yml`, `deploy/helm/skynet/values.yaml`).

Read [frontend](applications--frontend), [API](applications--api), and [worker](applications--worker) for entry points. Shared behavior is explained under [systems](systems).
