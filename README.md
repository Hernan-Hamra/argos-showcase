# ARGOS

**Personal AI assistant + business automation platform. Running in production.**

End-to-end AI platform that orchestrates 7 specialized agents, manages 78+ registered tools, and integrates Telegram, WhatsApp, and Email in a single coherent system. Built ground-up for a real use case: personal productivity + Argentine public-sector bid preparation.

---

## Problem

Individuals juggling consulting, personal tracking, and public-sector tenders rely on fragmented tools (Notion, WhatsApp, Telegram, spreadsheets, email) that don't talk to each other. Context is lost between channels. LLMs alone don't solve it — they hallucinate numbers, forget constraints, and can't take authorized actions in private systems.

## Solution

A unified assistant that:

- **Ingests** everything (WA, Telegram, email, manual input) into a single PostgreSQL source of truth.
- **Enforces rules via code**, not prompts: R1–R11 evaluator validates data before the LLM sees it; an SQL interceptor rewrites queries that would otherwise return hallucinated data.
- **Orchestrates 7 specialized agents** through a routing layer that picks the right model (Haiku/Sonnet/Opus) per task based on keywords + conjugations in Spanish.
- **Runs autonomous routines** via daemon (metrics, pattern detection, stale-session cleanup) independently of the LLM.
- **Notifies proactively** across channels — $0 additional tokens.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      USER INTERFACE                          │
│   Web App (Vue 3 + Vuetify)    │    Telegram    │  WhatsApp  │
└──────────────┬──────────────────┴────────┬───────┴────┬──────┘
               │                           │            │
               ▼                           ▼            ▼
┌─────────────────────────────────────────────────────────────┐
│                    ORCHESTRATION LAYER                       │
│  Session manager · Routine daemon · Model router · Hooks    │
└──────────────┬──────────────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────┐
│              LLM LAYER (Claude API + caching)                │
│   Tools (78+)  ·  7 Agents  ·  SQL Interceptor (R1-R11)     │
└──────────────┬──────────────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────┐
│              DATA LAYER — PostgreSQL (source of truth)       │
│   68 tables · 4-layer integrity enforcer · Multi-channel log │
└─────────────────────────────────────────────────────────────┘
```

## Stack

**Backend** · Python 3.12 · FastAPI · PostgreSQL 17 · SSE streaming
**Frontend** · Vue 3 + Vuetify + Pinia + Vite + TypeScript
**AI** · Anthropic Claude (Opus / Sonnet / Haiku) with prompt caching
**Integrations** · Telegram bot · WhatsApp via Baileys · IMAP/SMTP email · Groq (audio transcription)
**Infra** · Docker Compose · Digital Ocean · nginx · supervisord

## Key technical decisions

1. **Code over prompts for data validation.** The evaluator (R1–R11 rules) and SQL interceptor live in Python, not in system prompts. Result: 160 incorrect LLM outputs reduced to 9 correct ones on the same dataset.

2. **PostgreSQL as single source of truth.** Killed SQLite mid-project to remove fallback ambiguity. Every channel logs to the same 68 tables with an `origen` column for traceability.

3. **Prompt caching for cost efficiency.** Fixed-block + tools cached at 10% of normal cost. Real cost per conversation turn: ~$0.035. Monthly cost per active user: ~$18.

4. **Dual-layer routines.** LLM gets first shot; a daemon in Python is backup and enforces timeouts. If the LLM doesn't execute a routine in N messages, code takes over.

5. **16 code-level enforcements (EI / EB / ED / EP groups).** Authentication tunnels, DB sync, directory integrity, data fantasma prevention, FK validation, deletion guards — all in code, not relying on the LLM to self-regulate.

## Results

- **Running in production** (Digital Ocean droplet) since early 2026.
- **78+ tools** registered and tested.
- **4 channels** integrated (web, Telegram, WhatsApp, email).
- **582+ validated protocols** in the shared protocol DB.
- **Multi-user ready**: schema-per-user, 7-layer security stack.

---

## Source code

Private repository for confidentiality of proprietary logic and production data.
Architecture walkthrough, technical deep-dives, and curated code samples **available on request** for serious technical evaluations.

## Contact

hamrahernan@gmail.com · [LinkedIn](https://www.linkedin.com/in/hernan-hamra)
