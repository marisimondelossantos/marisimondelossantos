# Simon Santos

**AI Systems Engineer** — focused on the durable systems layers around foundation models: context engineering, inference control planes, agent evaluation, and sandboxed multi-agent harnesses.

## Focus Areas

- **Context Engineering & MCP:** Hybrid retrieval (BM25 + dense + RRF), hard token-budget packing, tool-output offloading, and native Model Context Protocol (MCP) servers.
- **Inference Control Planes:** Model routing, semantic caching, PII/prompt-injection guardrails, provider failover, and latency/cost telemetry.
- **Agent Evaluation & Red-Teaming:** Multi-step trajectory grading, adversarial safety checks, CI regression gates, and SFT/DPO data curation.
- **Agent Harnesses (MCP + A2A):** Durable checkpoint/replay state machines, sandboxed tool execution, human-in-the-loop gates, and cross-agent delegation.

## AI Systems Portfolio

| Stage | Project | Focus | Status |
| :--- | :--- | :--- | :--- |
| **Foundation** | [`contextkit`](https://github.com/marisimondelossantos/contextkit) | Token-budgeted hybrid memory & context engine with native MCP server | [![CI](https://github.com/marisimondelossantos/contextkit/actions/workflows/ci.yml/badge.svg)](https://github.com/marisimondelossantos/contextkit/actions/workflows/ci.yml) |
| **Intermediate** | [`infergate`](https://github.com/marisimondelossantos/infergate) | OpenAI-compatible AI gateway: cascading router, semantic cache, guardrails, OTel | [![CI](https://github.com/marisimondelossantos/infergate/actions/workflows/ci.yml/badge.svg)](https://github.com/marisimondelossantos/infergate/actions/workflows/ci.yml) |
| **Advanced** | [`traceval`](https://github.com/marisimondelossantos/traceval) | Multi-step agent trajectory evals, red-teaming, judge calibration, SFT/DPO export | [![CI](https://github.com/marisimondelossantos/traceval/actions/workflows/ci.yml/badge.svg)](https://github.com/marisimondelossantos/traceval/actions/workflows/ci.yml) |
| **Flagship** | [`aegis-harness`](https://github.com/marisimondelossantos/aegis-harness) | Durable sandboxed agent harness with MCP, A2A, HITL & trace replay UI | Live |

## Core Stack

`Python 3.12` · `uv` · `FastAPI` · `Pydantic v2` · `SQLite (FTS5 / sqlite-vec)` · `ONNX (fastembed)` · `MCP` · `A2A` · `Docker` · `GitHub Actions`
