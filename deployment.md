# Deployment

Deployment assets include API/worker and frontend Docker images, a LiteLLM gateway, and a Helm chart (`backend/Dockerfile`, `frontend/Dockerfile`, `deploy/litellm/docker-compose.yml`, `deploy/helm/skynet/values.yaml`). These are checked-in definitions, not evidence of a running cluster.

## Boundaries

`deploy/helm/skynet/README.md` describes backend/frontend services, optional database and PgBouncer, migrations, network policy, backups, and restore drills. `backend/core/storage/migrate.py` also coordinates schema bootstrap at process startup. `backend/SANDBOX_RUNTIME.md` requires immutable Vercel image digests, an offline dependency profile, parent-owned secrets, and runtime verification for protected work.

The checked-in staging workflow waits for frontend and API commits at URLs whose defaults still point to Railway (`.github/workflows/staging-deploy.yml`). A separate uptime workflow probes configured app and API URLs on a schedule (`.github/workflows/uptime.yml`). `scripts/release.sh` fetches refs and may create a production-release PR; reading this file is not authorization to run it.

| Key source files | Role |
| --- | --- |
| `deploy/helm/skynet/values.yaml` | Chart configuration |
| `deploy/helm/skynet/README.md` | Operator procedure and backup notes |
| `backend/SANDBOX_RUNTIME.md` | Image, network, and recovery requirements |
| `.github/workflows/ci.yml` | Validation definitions |
| `.github/workflows/staging-deploy.yml` | Staging commit check |

Treat the README checklist as a deployment plan, not as proof that any value is currently set (`deploy/helm/skynet/README.md`). See [security](security), [monitoring](how-to-monitor), and [readiness gaps](how-to-contribute--agentic-readiness).
