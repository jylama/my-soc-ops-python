<div align="center">

# 🎯 Soc Ops

### Social Bingo for In-Person Mixers

*Break the ice. Find your people. Get five in a row.*

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![HTMX](https://img.shields.io/badge/HTMX-powered-36C?style=flat-square)](https://htmx.org)

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

</div>

---

## What is Soc Ops?

Soc Ops is a **multiplayer social bingo game** designed for in-person events, workshops, and team mixers. Each player gets a unique 5×5 bingo card filled with prompts like *"has lived in another country"* or *"can juggle"* — then roams the room finding real people who match each square.

```
┌─────────┬─────────┬─────────┬─────────┬─────────┐
│  bikes  │ lived   │  has a  │ prefers │  plays  │
│ to work │ abroad  │   pet   │   tea   │ guitar  │
├─────────┼─────────┼─────────┼─────────┼─────────┤
│  speaks │  ran a  │  met a  │   can   │ skydiv- │
│ 2 langs │marathon │celebrity│ juggle  │  ing ✓  │
├─────────┼─────────┼─────────┼─────────┼─────────┤
│  loves  │   has   │  FREE   │ left-   │  has a  │
│ cooking │ garden  │ SPACE ⭐ │ handed  │  twin   │
├─────────┼─────────┼─────────┼─────────┼─────────┤
│  plays  │  does   │ hidden  │ loves   │been on  │
│  games  │  yoga   │ talent  │ spicy 🌶│   TV    │
├─────────┼─────────┼─────────┼─────────┼─────────┤
│collects │  read a │  knows  │traveled │born in  │
│something│  book ✓ │   ASL   │  Asia   │diff state│
└─────────┴─────────┴─────────┴─────────┴─────────┘
```

Hit **BINGO** when you've marked five squares in a row — diagonal, horizontal, or vertical!

---

## ✨ Features

- 🃏 **Unique boards** — every player gets a freshly shuffled card
- ⚡ **No page reloads** — HTMX delivers snappy, partial updates
- 🍪 **Session-based** — no login required; state lives in a cookie
- 🎉 **Bingo detection** — rows, columns, and diagonals all checked automatically
- 📱 **Works on any device** — grab your phone and start mingling

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | [FastAPI](https://fastapi.tiangolo.com) + Python 3.11 |
| Templates | [Jinja2](https://jinja.palletsprojects.com) |
| Interactivity | [HTMX](https://htmx.org) — zero JS framework |
| Validation | [Pydantic v2](https://docs.pydantic.dev) |
| Sessions | Starlette `SessionMiddleware` (cookie-based) |
| Dev tooling | [uv](https://github.com/astral-sh/uv) + [Ruff](https://github.com/astral-sh/ruff) |

---

## 🚀 Quick Start

```bash
# Install dependencies
uv sync

# Run the development server
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Then open **http://localhost:8000** in your browser — open multiple tabs to simulate different players!

---

## 📚 Workshop Lab Guide

This project is the hands-on foundation for a **GitHub Copilot Dev Days** workshop. Work through the parts to build the app using AI-assisted development:

| Part | Title | What you'll build |
|------|-------|-------------------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Overview & Checklist | Set up your environment |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Setup & Context Engineering | Teach Copilot your codebase |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend | Build the UI with AI |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Custom Quiz Master | Create a custom Copilot agent |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development | Orchestrate multiple AI agents |

> 📝 Prefer offline reading? Lab guides are also in the [`workshop/`](workshop/) folder.
