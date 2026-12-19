# Architecture (Scaffold Status)

This document describes the planned multi-agent setup reflected by the configuration files in this repository. Kanban application logic is not yet implemented in `backend/` or `frontend/`.

## Agents

- **Hermes (Orchestrator):** Planned planner/delegator configured via `hermes-config.yaml`.
- **OpenClaw (Executor):** Planned coding agent configured via `openclaw.json` and `slack.socket.patch.json5`.

## Model Routing

- `openclaw.json` sets the default primary model to `groq/llama-3.3-70b-versatile` (using an API key placeholder to be replaced via environment or local config).
- `hermes-config.yaml` is currently a template with blank `api_key` fields.

## Slack Channel Scheme

- `#sprint-main` — Human communication with Hermes (planning, decisions, status updates).
- `#agent-coder` — Task delegation from Hermes to OpenClaw.
- `#agent-log` — Raw agent activity logs.

## Current Codebase State

- `backend/`: Stock Laravel 13 skeleton with only the default `/` welcome route.
- `frontend/`: Stock Vite + React 19 template (`src/App.jsx`).