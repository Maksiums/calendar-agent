# Calendar Agent

A personal calendar assistant for turning short messages into calendar events.

The first version should stay deliberately small: parse one message, propose one calendar action, ask for confirmation, then write the event. The calendar plumbing should work before a local LLM is added.

## Current Direction

- Use Google Calendar as the first calendar provider, then sync it into Apple Calendar through the Apple ecosystem.
- Use Telegram as the first phone-friendly interface after the CLI/local testing path works.
- Keep calendar writes behind explicit confirmation.
- Prefer deterministic rules for validation, defaults, conflict warnings, and execution.
- Treat the LLM as a replaceable parser/planner adapter, not as the owner of the workflow.

## Setup

```bash
cd /Users/mz/Documents/calendar-agent/calendar-agent
uv sync
```

Run the generated package entry point:

```bash
uv run calendar-agent
```

Run checks:

```bash
uv run ruff check .
uv run ruff format --check .
uv run mypy src
```

Tests will live under `tests/` once the first behavior is implemented.

## Local Configuration

Copy `.env.example` to `.env` when integrations are added. The real `.env` file is ignored by git.

```bash
cp .env.example .env
```

## Architecture Notes

The intended shape is lightweight ports and adapters with DDD-lite naming. See `docs/architecture.md`.
