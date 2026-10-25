# Systems

The API, worker, and frontend share concerns that do not fit one application. This section covers [persistence](systems--persistence), [optimization](systems--optimization), [billing](systems--billing), [agents](systems--agents), [connectors](systems--connectors), [localization](systems--localization), [observability](systems--observability), and [benchmarks](systems--benchmarks) (`backend/core/api/app.py`, `backend/core/worker/engine.py`, `frontend/src/app/layout.tsx`).

Small supporting areas: notifications in `backend/core/notifications/notifier.py`, registry in `backend/core/registry/__init__.py`, telemetry in `backend/core/telemetry/__init__.py`, dataset profiling in `backend/core/service_gateway/datasets/__init__.py`, embeddings in `backend/core/service_gateway/embedding_pipeline/core.py`, and source adapters in `backend/core/connectors/registry.py`. Their user flows appear under [features](features).
