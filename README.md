# Hi, I'm Roman Zakapko 👋

**AI Automation Builder** · AI-assisted development (Claude Code) · LLM agents · process automation
Wrocław, Poland · 25 years old · originally from Ukraine · remote or hybrid (Wrocław)

I come to automation from operations, not from a classroom. For **3 years** I have worked as an
administrator in a high-volume parcel sort center, and on my own initiative I designed the error-check
tool that now runs on real shifts there. Since August 2026 I build Python backends, Telegram bots and
LLM-powered tools by directing AI coding agents.

I am hard-working and reliable: I learn fast, understand new processes quickly and see every task
through to a working result.

**How I work:** I don't write code by hand. I define the problem, the business rules and the
architecture, split the work between AI coding agents (Claude Code), and accept nothing without
automated tests, an independent review agent and a live run. I can walk through every decision in
these repositories in an interview or a live demo.

---

## Projects

| Project | What it is | Stack | Status |
|---|---|---|---|
| [**ai-resale-autopilot**](https://github.com/romazakapko150-star/ai-resale-autopilot) | Decision backend for marketplace reselling: deterministic profit / risk / policy engines return `ALLOW` / `REVIEW` / `BLOCK`; the LLM only advises | Python 3.13, FastAPI, PostgreSQL, Redis, Docker, Ollama | prototype, no real sales yet |
| [**amigozt-pc-bot**](https://github.com/romazakapko150-star/amigozt-pc-bot) | Telegram bot that configures a gaming PC for the Polish market and prices it in PLN | aiogram 3, async SQLAlchemy 2, Alembic, Pillow, OpenAI Images | Phase 1 done |
| Sort-center automation tool *(private, case study below)* | Browser userscript that checks outbound routes and flags mis-closed containers before trucks leave | JavaScript (userscript), data analysis | used on real shifts |
| MAXIMUM AI HUB *(private)* | Personal knowledge base + dashboard, scheduled local-LLM reports, orchestration of several parallel Claude Code sessions | Python, PowerShell, Ollama (Qwen) | in daily use |
| Telegram Bot Creator, flea-market bot *(private)* | Bot-ordering configurator; moderated Telegram marketplace | aiogram 3, SQLite | prototypes |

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

- **AI-assisted development:** Claude Code (parallel sessions, subagents, skills, hooks, scheduled tasks),
  specs and acceptance criteria for AI agents, verification through tests, review agents and live runs
- **AI / LLM:** local LLMs (Ollama, Qwen), Claude and OpenAI-compatible APIs, embeddings and retrieval with
  sources, structured output with validation, LLM guardrails & human-in-the-loop, faster-whisper, TTS
- **Systems I build and run (code written by AI agents):** Python 3.13, FastAPI, PostgreSQL, Redis, SQLite,
  Docker Compose, Telegram Bot API (aiogram 3), REST APIs, webhooks, OAuth 2, pytest, Git, PowerShell
- **Operations & data:** sort-center processes, shift KPIs, operational data analysis, threshold design
- **Delivery skills (demo projects):** Excel / Google Sheets automation, KSeF XML to Excel, supplier CSV to
  Allegro / BaseLinker import, PDF catalogues, Amazon KDP books, 3D models and renders (Blender), HTML/CSS
- **Strengths:** fast learner, responsible, attention to detail, own initiative
- **Now learning:** n8n

**Languages:** Ukrainian (native) · Russian (fluent) · English (B1) · Polish (A2)
