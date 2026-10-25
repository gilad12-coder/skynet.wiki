# Optimization engines

Active contributors: Gilad Morad (recent local history for `backend/core/service_gateway/`).

## Purpose

DSPy optimization and black-box Optimize Anything have separate paths under `backend/core/service_gateway/optimization/` and `backend/core/service_gateway/optimization/blackbox/` (`AGENTS.md`).

## How it works

DSPy program compilation and results pass through `backend/core/service_gateway/optimization/core.py`, `backend/core/service_gateway/optimization/optimizers.py`, and `backend/core/service_gateway/optimization/artifacts.py`. Black-box engine selection lives in `backend/core/service_gateway/optimization/blackbox/registry.py`; the pinned GEPA bridge is `backend/core/service_gateway/optimization/blackbox/upstream.py`. `backend/core/service_gateway/optimization/blackbox/sandbox.py` defines testable runtime/session protocols and the managed runtime.

| Key source files | Role |
| --- | --- |
| `backend/core/service_gateway/optimization/core.py` | DSPy run logic |
| `backend/core/service_gateway/optimization/blackbox/registry.py` | Engine capabilities/catalog |
| `backend/core/service_gateway/optimization/blackbox/runner.py` | Black-box run orchestration |
| `backend/core/service_gateway/optimization/blackbox/scorer.py` | Candidate scoring |
| `backend/core/service_gateway/optimization/training_ground/registry.py` | Benchmark/training adapters |

The worker is the control plane, not the place for user code to run (`backend/core/worker/engine.py`, `backend/SANDBOX_RUNTIME.md`). Read [submission](features--submission), [execution security](security), and [recovery](features--results-and-serving) before changing engine contracts.
