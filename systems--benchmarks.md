# Agent benchmarks

Active contributors: Gilad Morad (recent local history for `benchmarks/agent_bench/README.md`).

## Purpose

The agent benchmark compares assistant harnesses over the same recorded tool schemas and a simulated in-memory world (`benchmarks/agent_bench/README.md`, `benchmarks/agent_bench/tools.json`, `benchmarks/agent_bench/bench/fixtures.py`).

## How it works

Task definitions include deterministic final-state checks and an oracle; the runner gives each attempt its own mock MCP/JSON world (`benchmarks/agent_bench/README.md`, `benchmarks/agent_bench/TASKS.md`, `benchmarks/agent_bench/bench/server.py`). This differs from the load harness, which exercises containerized services with deterministic model backends (`backend/load_tests/README.md`).

| Key source files | Role |
| --- | --- |
| `benchmarks/agent_bench/README.md` | Scope, commands, historic results, limits |
| `benchmarks/agent_bench/tools.json` | Recorded tool schemas |
| `benchmarks/agent_bench/bench/fixtures.py` | Simulated initial world |
| `benchmarks/agent_bench/bench/validate.py` | Task validity checks |
| `backend/load_tests/README.md` | Distinct service-load gate |

The benchmark explicitly excludes production approval cards, tool phasing, and streaming; its backends do not measure real API failure or latency (`benchmarks/agent_bench/README.md`). Treat recorded results as historical, not a current run. See [product agents](systems--agents) and [agentic readiness](how-to-contribute--agentic-readiness).
