# AGENTS.md

## Project Overview

This repo benchmarks Temporal workflow latency across different optimization patterns. It is a **demonstration and measurement tool**, not a production application. The primary goal is comparing apples-to-apples latency numbers across five scenarios using a shared web UI.

**Stack:**
- `temporal-java/` — Java worker (primary implementation, Gradle)
- `temporal-go/` — Go worker (secondary implementation, ~8% faster than Java)
- `web/` — SvelteKit frontend + Node.js API server that triggers workflows and displays latency stats
- Root `justfile` — single entrypoint for all dev commands

---

## Architecture

```
Browser → web (SvelteKit + Node API) → Temporal Service → Java or Go Worker
```

The web server acts as the Temporal **client**. It starts workflows and collects latency measurements. The worker runs separately and processes tasks. Both connect to the same Temporal namespace via env vars.

---

## The Five Scenarios

Each scenario is a distinct latency optimization pattern — preserve all five when refactoring:

| Scenario | Key Pattern |
|---|---|
| Run Workflow (Regular Activities) | Baseline: full round-trip, standard activities |
| Run Workflow (Local Activities) | Same flow, local activities skip server round-trip |
| Update-With-Start (Regular Activities) | "Early Return" — client gets result before workflow completes |
| Update-With-Start (Local Activities) | Early Return + local activity inside the update handler |
| Eager Workflow Start | First workflow task dispatched locally, bypassing server match |

**Do not conflate these patterns.** Local activities and Eager Workflow Start are different optimizations. Update-With-Start is about *when* the client gets a response, not about activity type.

---

## Key Temporal Concepts (don't get these wrong)

- **Local Activities** run in the same process as the worker — no server round-trip. Limited to short durations within the workflow task timeout.
- **Eager Workflow Start** collocates the starter and worker so the first workflow task is returned in the start response itself, skipping the server match step entirely.
- **Update-With-Start** sends an update and a workflow start as a single atomic operation. The update handler can return early to the client while the workflow continues running asynchronously.
- **Workflow determinism is non-negotiable.** Never use random values, current time (`time.Now()` / `System.currentTimeMillis()`), or non-deterministic APIs directly in workflow code. Use `workflow.Now()` and SDK-provided equivalents.

---

## Dev Commands

All commands run from the repo root via `just`:

```bash
just run_temporal      # Start the Java worker
just run_web           # Start the web server
```

Before running any `just` commands, unset conflicting env vars:

```bash
unset TEMPORAL_TASK_QUEUE TEMPORAL_CONNECTION_NAMESPACE TEMPORAL_CONNECTION_TARGET \
      TEMPORAL_CONNECTION_MTLS_KEY_FILE TEMPORAL_CONNECTION_MTLS_CERT_CHAIN_FILE \
      TEMPORAL_CONNECTION_WEB_PORT CALLER_API_PORT PUBLIC_WEB_URL
```

Web UI is available at `http://0.0.0.0:5178` by default.

For the Go worker, see `temporal-go/README.md`.

---

## Environment Configuration

Copy `.env.template` to `.env` and fill in values before starting. Key variables:

- `TEMPORAL_CONNECTION_NAMESPACE` — namespace name (e.g. `default` for local)
- `TEMPORAL_CONNECTION_TARGET` — Temporal server address (e.g. `localhost:7233`)
- `TEMPORAL_CONNECTION_MTLS_KEY_FILE` / `TEMPORAL_CONNECTION_MTLS_CERT_CHAIN_FILE` — for Temporal Cloud mTLS
- `CALLER_API_PORT` — port for the Node API server
- `PUBLIC_WEB_URL` — base URL the SvelteKit app uses to reach the API

---

## Temporal Service Requirements

- **Local dev:** `brew install temporal && temporal server start-dev`
- **Temporal Cloud:** mTLS cert + key required; Eager Workflow Start and Update-With-Start are enabled by default for Cloud users
- **Self-hosted:** Temporal Server ≥ 1.26.2 for Update-With-Start; ≥ 1.29.0 for Eager Workflow Start

---

## Build & Dependencies

**Java worker** (from repo root):
```bash
./gradlew build   # or gradlew.bat on Windows
```

**Web server** (one-time setup):
```bash
cd web && npm install
```

**Go worker** — see `temporal-go/` for its own module and build instructions.

---

## What Belongs Where

- Workflow logic → `temporal-java/` or `temporal-go/` only. Never put workflow/activity code in `web/`.
- Latency measurement and scenario triggering → `web/` (Node API layer).
- Shared config → `.env` file at repo root, read by both the worker and web server.

---

## Adding a New Scenario

1. Implement the workflow + activity in both `temporal-java/` and `temporal-go/` to keep parity.
2. Register a new scenario entry in the web API.
3. Add a corresponding row in the web UI results table.
4. Document the optimization pattern it demonstrates in this file under **The Five Scenarios**.

---

## Common Pitfalls

- **Forgetting to unset env vars** before running `just` commands causes silent misconfiguration — the unset block above is required, not optional.
- **Testing latency on a cold worker** produces misleading numbers. Run a warm-up workflow before recording measurements.
- **Comparing Java and Go numbers directly** requires identical hardware and network conditions — the ~8% Go advantage is environment-sensitive.
- **Enabling Eager Workflow Start on Cloud** requires `Request-Eager-Start: true` in start options per workflow — Generally available in Temporal Cloud as of time of writing (April 2026).