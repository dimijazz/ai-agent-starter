# AI Agent Starter Kit

A production-ready boilerplate for building autonomous AI agents with multi-model orchestration.

## What This Is

A starter template for building AI agents that can:
- **Plan & Execute** — Break complex tasks into steps and execute them autonomously
- **Multi-Model Orchestration** — Route tasks to the right model (GPT-4, Claude, Gemini) based on complexity
- **Tool Integration** — Connect to APIs, databases, and external services
- **Memory & Context** — Maintain conversation history and long-term memory
- **Self-Correction** — Detect failures and retry with alternative approaches

## Architecture

```
┌─────────────────────────────────────────────┐
│                 Orchestrator                 │
│         (Task Planning & Routing)            │
├──────────┬──────────┬──────────┬────────────┤
│  Claude  │   GPT    │  Gemini  │  Local LLM │
│  (Deep   │  (Fast   │  (Large  │  (Private  │
│  reason) │  tasks)  │  context)│  data)     │
├──────────┴──────────┴──────────┴────────────┤
│              Tool Layer                      │
│  Gmail │ Sheets │ CRM │ Voice │ Browser     │
├─────────────────────────────────────────────┤
│          Memory & State Manager              │
│     (Conversation + Long-term + Goals)       │
└─────────────────────────────────────────────┘
```

## Features

- **Goal Engine** — Define high-level goals, agent breaks them into executable steps
- **Scheduler** — Cron-based task scheduling for recurring operations
- **CRM Integration** — Built-in client tracking and interaction logging
- **Voice AI** — Text-to-speech and speech-to-text via Twilio
- **Browser Automation** — Web scraping, form filling, data extraction
- **Email Automation** — Read, compose, send, and manage email campaigns
- **Document Generation** — Proposals, reports, and presentations

## Quick Start

```bash
# Clone the repository
git clone https://github.com/dimijazz/ai-agent-starter.git
cd ai-agent-starter

# Install dependencies
pip install -r requirements.txt

# Configure your API keys
cp .env.example .env

# Run the agent
python main.py
```

## Configuration

```python
# config.py
MODELS = {
    "planning": "claude-opus-4-6",      # Complex reasoning
    "execution": "claude-sonnet-4-6",   # Fast execution
    "research": "gemini-2.0-flash",     # Large context research
}

TOOLS = [
    "gmail", "google_sheets", "google_docs",
    "twilio_voice", "browser", "crm",
    "image_gen", "web_search"
]
```

## Use Cases

| Industry | Agent Role | What It Does |
|----------|-----------|--------------|
| Home Services | AI Receptionist | Answers calls, books appointments, sends confirmations |
| Healthcare | Patient Intake | Collects info, schedules visits, sends reminders |
| Real Estate | Lead Qualifier | Responds to inquiries 24/7, qualifies leads, schedules showings |
| E-commerce | Support Agent | Handles returns, tracks orders, upsells products |
| Legal | Client Intake | Screens potential clients, collects case details, schedules consultations |

## Tech Stack

- **Python 3.11+** — Core runtime
- **LangChain / LangGraph** — Agent orchestration
- **FastAPI** — API endpoints
- **PostgreSQL** — Persistent storage
- **Redis** — Task queue and caching
- **Docker** — Containerized deployment

## Built With

This starter kit is based on patterns from [TodsAi](https://todsai.com), an AI operations platform with 90+ integrated tools and autonomous goal engines.

## License

MIT License — use it, modify it, build with it.

## Author

**Dimitrios Giannopoulos**
- [Upwork](https://www.upwork.com/freelancers/~01bc5db9270123b7ac) — Top Rated, 100% Job Success
- [TodsAi](https://todsai.com) — AI Operations Platform
