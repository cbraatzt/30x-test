# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this directory is

**Estación 4 deliverable workspace** for the Hardcore AI / 30X course. It contains the working example of the **AI-DLC Inception phase** applied to **EntreVista AI** — an agentic interview platform that conducts conversational screenings via Telegram.

## Directory layout

| Path | Purpose |
| :--- | :--- |
| `estacion4-runbook.md` | Student playbook for Station 4 (Inception phase guide) |
| `agentic_interviewer_ai/` | Live AI-DLC project — all Inception artifacts are here |
| `agentic_interviewer_ai/PRD_agentic_interviewer_ai.md` | Product Requirements Document for EntreVista AI |
| `agentic_interviewer_ai/CLAUDE.md` | AI-DLC core-workflow rules (governs the AI agent) |
| `agentic_interviewer_ai/aidlc-docs/` | All Inception-phase artifacts |
| `aidlc-rules/` | Upstream AI-DLC rule detail files (v0.1.5, AWS source) |
| `docs/` | Supplementary docs (ADR template, architecture prompts) |

## Current AI-DLC state

All **Inception** stages are complete (`agentic_interviewer_ai/aidlc-docs/aidlc-state.md`):

- [x] Workspace Detection
- [x] Requirements Analysis
- [x] User Stories
- [x] Workflow Planning
- [x] Application Design
- [x] Units Generation

Next phase: **Construction** (Station 5). Each of the 7 units below needs to go through Functional Design → NFR Requirements → NFR Design → Infrastructure Design → Code Generation → Test.

## EntreVista AI architecture

**Pattern**: Polyglot Multi-Lambda Microservices + Polyrepo  
**Session state**: MongoDB only (stateless Lambdas)

```
Telegram API ──► telegram-bot (Node.js/Telegraf, Lambda)
                      │
                      ▼
              conversation-lambda (Python/FastAPI + Claude Agent SDK, Lambda)
              ├── calls evaluation-lambda   (Python/FastAPI, Lambda)
              ├── calls campaign-lambda     (Python/FastAPI + RAG, Lambda)
              └── calls compliance-lambda  (Python/FastAPI, Lambda)

Recruiter browser ──► dashboard (React/TypeScript/Vite, CloudFront + S3)
                           └── calls auth-lambda (Python/FastAPI, Lambda)
                               + all backend lambdas

Data stores: MongoDB Atlas · AWS S3 · Pinecone (vector DB) · AWS Secrets Manager
```

## Units and build sequence

All repos share the same Makefile interface: `make install` · `make test` · `make build` · `make deploy`

| Unit | Repo | Runtime | Wave |
| :--- | :--- | :--- | :--- |
| 6 — auth-lambda | `entrevista-auth` | Python 3.12 / FastAPI + Mangum | 1 |
| 5 — compliance-lambda | `entrevista-compliance` | Python 3.12 / FastAPI + Mangum | 1 |
| 4 — campaign-lambda | `entrevista-campaign` | Python 3.12 / FastAPI + Mangum | 1 |
| 3 — evaluation-lambda | `entrevista-evaluation` | Python 3.12 / FastAPI + Mangum | 2 |
| 2 — conversation-lambda | `entrevista-conversation` | Python 3.12 / FastAPI + Claude SDK | 3 |
| 1 — telegram-bot | `entrevista-telegram-bot` | Node.js 20 / Telegraf | 4 |
| 7 — dashboard | `entrevista-dashboard` | React 18 / TypeScript / Vite | 4 |

All Python repos use `pyproject.toml` with `uv`. Lambda build artifact is `dist/<service>.zip`.

## How to continue work (Construction phase)

1. Open `agentic_interviewer_ai/` as the Claude Code workspace root — the `CLAUDE.md` there loads the AI-DLC workflow rules.
2. The agent will automatically load rule details from `agentic_interviewer_ai/.aidlc-rule-details/`.
3. Start with **Unit 6 (auth-lambda)** — smallest unit, blocks all dashboard work.
4. For each unit the agent will ask for approval at each construction sub-stage before proceeding.

## AI-DLC rule details location

When executing any AI-DLC phase from within `agentic_interviewer_ai/`, rule detail files are resolved from:
```
agentic_interviewer_ai/.aidlc-rule-details/<category>/<phase>.md
```

The same rules exist in `aidlc-rules/aws-aidlc-rule-details/` (upstream source).
