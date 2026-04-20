# Copilot Workspace Instructions

## Mandatory Development Checklist

Run these **before every commit** — all must pass:

```bash
uv run ruff check .   # Lint
uv run pytest         # Test
```

- Code follows Python conventions (snake_case, type hints)
- No unused variables or imports

## Project Overview

**Soc Ops** — Social Bingo (FastAPI + Jinja2 + HTMX). Routes return HTML fragments via `templates/components/`; HTMX handles partial page updates. No JS frameworks.

## Architecture

- `app/main.py` — FastAPI routes & HTMX endpoints
- `app/models.py` — Pydantic models (`frozen=True`): `GameState`, `BingoSquareData`, `BingoLine`
- `app/game_logic.py` — Board generation & bingo detection
- `app/game_service.py` — `GameSession` dataclass, cookie-based sessions (`SessionMiddleware`)
- `app/templates/components/` — Jinja2 fragments (`bingo_board`, `bingo_modal`, `game_screen`, `start_screen`)
- `app/static/css/app.css` — Custom utility classes (see `css-utilities.instructions.md`)
- `tests/` — API tests (`httpx.AsyncClient`) + pure unit tests

## Conventions

- `GameState` enum: `START` → `PLAYING` → `BINGO`
- Dev server: `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`
- Never use VS Code Simple Browser — HTMX requires a full browser

## Important

- Never use VS Code Simple Browser to preview the app — HTMX requires a full browser
- Use `Start-Process "http://localhost:8000"` or instruct the user to open the URL manually
