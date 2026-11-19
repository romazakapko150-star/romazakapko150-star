# Hi, I'm Roman Zakapko 👋

**AI Automation Engineer** · Python · LLM agents · process automation
Wrocław, Poland · originally from Ukraine · remote-first

I come to automation from operations, not from a classroom. For **3 years** I have worked as an
administrator in a high-volume parcel sort center, and on my own initiative I built the automation
tool that now runs on real shifts there. Since August 2026 I design and ship Python backends,
Telegram bots and LLM-powered tools.

**How I work:** the code in these projects was written together with AI coding agents (Claude Code).
I own the architecture, the business rules and the guardrails, I review and test every change, and I
can walk through any decision in these repositories in an interview or a live demo.

---

## Projects

| Project | What it is | Stack | Status |
|---|---|---|---|
| [**ai-resale-autopilot**](https://github.com/romazakapko150-star/ai-resale-autopilot) | Decision backend for marketplace reselling: deterministic profit / risk / policy engines return `ALLOW` / `REVIEW` / `BLOCK`; the LLM only advises | Python 3.13, FastAPI, PostgreSQL, Redis, Docker, Ollama | prototype, no real sales yet |
| [**amigozt-pc-bot**](https://github.com/romazakapko150-star/amigozt-pc-bot) | Telegram bot that configures a gaming PC for the Polish market and prices it in PLN | aiogram 3, async SQLAlchemy 2, Alembic, Pillow, OpenAI Images | Phase 1 done |
| Sort-center automation tool *(private, case study below)* | Browser userscript that checks outbound routes and flags mis-closed containers before trucks leave | JavaScript (userscript), data analysis | used on real shifts |
| MAXIMUM AI HUB *(private)* | Personal knowledge base + dashboard, scheduled local-LLM reports, orchestration of several parallel Claude Code sessions | Python, PowerShell, Ollama (Qwen) | in daily use |
| Telegram Bot Creator, flea-market bot *(private)* | Bot-ordering configurator; moderated Telegram marketplace | aiogram 3, SQLite | prototypes |
| CS Video Factory *(private, WIP)* | Pipeline that auto-edits Shorts from game clips: scene detection, subtitles, TTS | ffmpeg, OpenCV, faster-whisper, TTS | WIP, nothing published yet |

### Case study — automation tool for a parcel sort center

The code and everything about my employer stay private; this is the anonymised story.

- **Problem:** containers closed on the wrong route are only discovered after the truck has left.
- **What I built:** a browser userscript that walks through every outbound route and flags suspicious
  containers. ~11,000 lines, ~30 releases, 71 built-in self-checks, EN / UK / PL interface, user guide
  for colleagues.
- **Data behind it:** I analysed 233 trailers · 5,018 containers · 131,601 parcels. Fill rates differ
  by destination, so one global threshold was wrong — I replaced it with per-destination thresholds for
  98 destinations. Zero false positives on a replay of live data.
- **Result:** in one month, on my shifts alone, it flagged 200+ potential shipping errors before
  departure (my own count). Time savings were not measured.

---

## Skills

- **AI / LLM:** local LLMs (Ollama, Qwen), OpenAI-compatible APIs, OpenAI Images, structured output
  validated with Pydantic, LLM guardrails & human-in-the-loop, orchestration of AI coding agents,
  faster-whisper, TTS
- **Backend:** Python 3.13, FastAPI, Pydantic 2, async SQLAlchemy 2, REST APIs, webhooks, OAuth 2, httpx
- **Data & infra:** PostgreSQL, Redis, SQLite, Alembic, Docker Compose, scheduled jobs, data analysis
- **Automation:** Telegram Bot API (aiogram 3), browser userscripts, PowerShell
- **Quality:** pytest, pytest-asyncio, Ruff, Mypy
- **Now learning:** RAG (Qdrant + local LLM + FastAPI), n8n

**Languages:** Ukrainian (native) · Russian (fluent) · English (B1) · Polish (A2)
