🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# Soc Ops 🎉

**Soc Ops** is a fast, in-person social bingo game built with FastAPI + Jinja2.
Start a board, meet people who match each square, and race to 5 in a row.

## Why this project?

Soc Ops is a small but practical app for:

- team offsites and internal events
- hackathon demos
- learning server-rendered UX with HTMX-style interactions
- practicing AI-assisted development workflows in the included workshop

## What you get

- ✅ Session-based multiplayer-friendly flow (one board per browser session)
- ✅ Instant square toggles and bingo detection
- ✅ Clean mobile-first game screen
- ✅ Workshop track for prompt engineering + multi-agent development

## 🚀 Quick Start

```bash
python -m pip install fastapi itsdangerous jinja2 "uvicorn[standard]"
python -m uvicorn app.main:app --reload
```

Open: `http://127.0.0.1:8000`

## 🧪 Validate Locally

```bash
python -m pytest
python -m ruff check .
```

## 📚 Workshop / Lab Guide

| Part | Title |
|------|-------|
| [**00**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=00-overview) | Overview & Checklist |
| [**01**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=01-setup) | Setup & Context Engineering |
| [**02**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=02-design) | Design-First Frontend |
| [**03**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=03-quiz-master) | Custom Quiz Master |
| [**04**](https://copilot-dev-days.github.io/agent-lab-python/docs/step.html?step=04-multi-agent) | Multi-Agent Development |

> 📝 You can also read all steps offline in [`workshop/`](workshop/).

## 🤝 Contributing & Support

- See [CONTRIBUTING.md](CONTRIBUTING.md)
- See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- See [SECURITY.md](SECURITY.md) and [SUPPORT.md](SUPPORT.md)
