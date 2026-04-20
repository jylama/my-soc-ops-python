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

**Cat Café Bingo** — A cozy coffee-shop-themed Social Bingo game (FastAPI + Jinja2 + HTMX). Routes return HTML fragments via `templates/components/`; HTMX handles partial page updates. No JS frameworks.

## Design Guide

### Theme: Cozy Cat Café
The app uses a warm, playful "coffee shop with books and cats" aesthetic. All UI should feel cozy, whimsical, and inviting.

### Color Palette (CSS variables in `:root`)
| Variable | Hex | Role |
|---|---|---|
| `--cafe-espresso` | `#3E2723` | Primary dark (text, buttons) |
| `--cafe-dark-roast` | `#4E342E` | Chalkboard backgrounds |
| `--cafe-mocha` | `#6D4C41` | Secondary text |
| `--cafe-cinnamon` | `#C0725E` | Warm accent, hover states |
| `--cafe-caramel` | `#D4A574` | Decorative accents |
| `--cafe-latte` | `#FFF8E7` | Page background |
| `--cafe-cream` | `#FFFDF7` | Card/surface backgrounds |
| `--cafe-rose` | `#F2C4D0` | Marked bingo squares |
| `--cafe-rose-deep` | `#E8A0BF` | Marked square borders |
| `--cafe-sage` | `#A8C5A0` | Winning line squares |
| `--cafe-sage-light` | `#C8DFC4` | Winning square background |
| `--cafe-warm-gray` | `#A8998A` | Muted text, instructions |
| `--cafe-light-gray` | `#E8E0D8` | Borders, dividers |

### Typography
- **Headings**: `Playfair Display` (serif) — loaded via Google Fonts, use `.font-display`
- **Body**: `Quicksand` (sans-serif) — default body font
- Never fall back to generic system fonts (Inter, Arial, Roboto)

### Key Components
- **`.btn-cafe`** — Espresso-colored pill button with warm shadow
- **`.btn-back`** — Subtle mocha text button
- **`.chalkboard`** — Dark roast card with caramel heading text (used for "How to play")
- **`.bingo-square`** — Cream background, warm brown border. States: `--marked` (rose), `--winning` (sage), `--free` (caramel gradient)
- **`.cafe-header`** — Cream background header with espresso text
- **`.bingo-bar`** — Sage gradient banner for bingo indicator

### Animations
| Class | Effect | Use |
|---|---|---|
| `.animate-steam` | Rising wiggle, fades out | Decorative steam on start screen |
| `.animate-purr` | Gentle pulse/vibrate | Win modal celebration |
| `.animate-float` | Slow up-down bob | Floating emoji decorations |
| `.bingo-grid .bingo-square` | Staggered `fadeSlideIn` | Board entrance (auto via nth-child delays) |

### Emoji Decorations
- ☕ coffee, 🐱 cat, 📚 books — title/header accents
- 🐾 paw prints — marked square indicators (replaces checkmarks)
- ☁️ clouds — animated steam on start screen
- Use emoji sparingly for personality, not as primary UI elements

### Design Rules
1. Always use CSS variables for colors — never hardcode hex values in templates
2. Warm tones only — no cold grays or blues
3. Use `.font-display` for headings, default Quicksand for body
4. Shadows use warm-tinted `rgba(62, 39, 35, ...)` — never pure black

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
