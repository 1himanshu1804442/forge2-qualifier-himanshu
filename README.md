# Forge 2 Qualifier: Kanban Board (Scaffold)

[![CI](https://github.com/1himanshu1804442/forge2-qualifier-himanshu/actions/workflows/ci.yml/badge.svg)](https://github.com/1himanshu1804442/forge2-qualifier-himanshu/actions/workflows/ci.yml)

This repository currently contains the **initial starter scaffold** for the Forge 2 Qualifier Kanban board project. No Kanban board models, controllers, API routes, or frontend board views have been implemented yet.

## What Is Currently in This Repository

- `backend/` — Default Laravel 13 skeleton (`composer.json`, welcome route in `routes/web.php`, default User migration and PHPUnit examples).
- `frontend/` — Default Vite + React 19 starter template (`src/App.jsx` shows the default counter view).
- `openclaw.json` — OpenClaw configuration template referencing environment variables for Slack Socket Mode and Groq (`groq/llama-3.3-70b-versatile`) with a placeholder API key.
- `hermes-config.yaml` — Hermes configuration template with empty secret fields.
- `slack.socket.patch.json5` — Slack Socket Mode patch referencing `SLACK_APP_TOKEN` and `SLACK_BOT_TOKEN` environment variables.
- `skills/status-report/SKILL.md` — Agent skill definition for structured Slack status reports.
- `.env.example` — Placeholder environment variable names (`SLACK_APP_TOKEN`, `SLACK_BOT_TOKEN`, `GROQ_API_KEY`, `GEMINI_API_KEY`, `SLACK_ALLOW_ALL_USERS`).
- `ARCHITECTURE.md` — High-level overview of the planned multi-agent setup.
- `agent-log.md` — Empty log template.
- `screenshots/README.md` — Checklist of screenshots to add after implementation.

## Local Setup (Scaffold)

1. Copy `.env.example` to `.env` and supply real credentials locally (never commit `.env`).
2. **Backend (Laravel):**
   ```bash
   cd backend
   composer install
   cp .env.example .env
   php artisan key:generate
   php artisan serve
   ```
3. **Frontend (Vite + React):**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

## Models Referenced in Config

- Primary model configured in `openclaw.json`: `groq/llama-3.3-70b-versatile`.