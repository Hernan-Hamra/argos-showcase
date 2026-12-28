# ARGOS

**Multi-agent system for business process automation. Built from scratch, in daily real use.**

End-to-end AI platform that orchestrates specialized agents and integrates multiple channels (Telegram, WhatsApp, email, web) into a single coherent system. Built ground-up for a real use case: personal productivity + Argentine public-sector bid preparation.

---

## Problem

Professionals juggling consulting, personal tracking, and public-sector tenders rely on fragmented tools (Notion, WhatsApp, Telegram, spreadsheets, email) that don't talk to each other. Context is lost between channels. LLMs alone don't solve it — they hallucinate numbers, forget constraints, and can't take authorized actions in private systems.

## Solution

A unified assistant that:

- **Ingests** everything (WhatsApp, Telegram, email, manual input) into a single source of truth.
- **Enforces rules via code**, not prompts. A code-level validation layer intercepts and corrects LLM outputs before they reach the user, turning hallucinated data into trustworthy data.
- **Orchestrates multiple specialized agents** through a routing layer that picks the right model (Haiku / Sonnet / Opus) per task based on the type of request.
- **Runs autonomous routines** via a background daemon (metrics, pattern detection, cleanup) independently of the LLM.
- **Notifies proactively** across channels — with zero additional LLM tokens.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      USER INTERFACE                          │
│     Web App       │     Telegram       │      WhatsApp       │
└──────────────┬────┴─────────┬──────────┴─────────┬───────────┘
               │              │                    │
               └──────────────┼────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    ORCHESTRATION LAYER                       │
│  Session manager · Routine daemon · Model router · Hooks    │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│              LLM LAYER (with prompt caching)                 │
│    Tool catalog  ·  Multi-agent routing  ·  Validation      │
└──────────────────────────────┬──────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────┐
│              DATA LAYER — relational (source of truth)       │
│   Integrity enforcement · Multi-channel event log           │
└─────────────────────────────────────────────────────────────┘
```

## Stack

**Backend** · Python · FastAPI · PostgreSQL + pgvector · SSE streaming
**Frontend** · Vue 3 + Vuetify + Pinia + Vite + TypeScript
**AI** · Anthropic Claude (Opus / Sonnet / Haiku) with prompt caching · MCP · hybrid RAG
**Integrations** · Telegram · WhatsApp (via Baileys) · Gmail (IMAP / SMTP) · Audio transcription · Odoo ERP
**Infra** · Docker · DigitalOcean · nginx · GitHub Actions

## Key technical decisions

1. **Code over prompts for data validation.** Validation rules live in Python, not in system prompts. Hallucinated or inconsistent LLM outputs get corrected at the interceptor layer before reaching the user — dramatic reduction in wrong answers on the same dataset.

2. **Single source of truth.** Relational database as the one place every channel writes to, with per-event traceability. No fallback ambiguity.

3. **Prompt caching for cost efficiency.** Fixed-block + tools cached at a fraction of normal cost. Production cost per conversation is marginal, making the platform sustainable at scale.

4. **Dual-layer routines.** LLM gets first shot; a Python daemon is backup and enforces timeouts. If the LLM doesn't execute a scheduled routine, code takes over.

5. **Code-level enforcement throughout the stack.** Authentication tunnels, DB sync, directory integrity, data-fabrication prevention, FK validation, deletion guards — all in code, not relying on the LLM to self-regulate.

## Results

- **In daily real use** to manage projects and public tenders for a technology company.
- **120 tools** available via MCP.
- **20 state machines** for tenders, quotes, tasks and communications: no step is skipped and every transition is logged.
- **270+ automated controls**, with human approval for irreversible actions. A repeated error becomes a new control, with its own test.
- **Channels:** WhatsApp, Telegram, Gmail, web and audio, plus integration with the Odoo ERP.

Built with [AIEF](https://github.com/Hernan-Hamra/aief-showcase), my own platform for software engineering with AI agents.

---

## Source code

Private repository for confidentiality of proprietary logic and production data.
Architecture walkthrough, technical deep-dives, and curated code samples **available on request** for serious technical evaluations.

## Contact

hamrahernan@gmail.com · [LinkedIn](https://www.linkedin.com/in/hernan-hamra)
