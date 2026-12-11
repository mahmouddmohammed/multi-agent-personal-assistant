# Multi-User Personal Assistant

> A full-stack, multi-agent AI assistant built with **LangGraph**, **FastAPI**, **React**, and **PostgreSQL**. An orchestrator splits each request into subtasks, runs them in parallel across seven specialist agents, and merges the results into one reply, with human approval before sensitive actions.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-multi--agent-1C3C3C)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Design](#system-design)
  - [High-level architecture](#high-level-architecture)
  - [Agent workflow](#agent-workflow)
  - [Worker subgraphs](#worker-subgraphs)
  - [Human-in-the-loop and persistence](#human-in-the-loop-and-persistence)
  - [Application architecture](#application-architecture)
- [Screenshots](#screenshots)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Admin Panel](#admin-panel)
- [Roadmap](#roadmap)

---

## Overview

This project turns a LangGraph prototype into a usable multi-user product. People can register, chat with a team of specialist agents, approve or reject sensitive actions, and return to their saved conversations later.

For every message, an **orchestrator** LLM call decomposes the request into subtasks and tags each one with the right worker. The subtasks run **in parallel**, and an **aggregator** merges the outputs into a single response. For example:

> *"Summarize this article, then draft an email to my manager about it, and find me a flight to Dubai next Friday."*

becomes three independent subtasks handled at the same time by the `summarize`, `email_write`, and `flight_booking` workers.

The workflow patterns used are **Orchestrator-Worker**, **Evaluator-Optimizer** (self-critique loop), and **ReAct** (tool-calling loop).

## Features

- **Multi-agent orchestration**: one orchestrator, seven specialist workers, one aggregator.
- **Parallel execution**: subtasks fan out through LangGraph's `Send` API.
- **Seven specialist workers**:
  | Worker | What it does |
  |---|---|
  | `email_classify` | Classifies emails, for example by urgency |
  | `email_write` | Drafts emails with a self-critique loop and human review |
  | `extract_info` | Extracts structured information, classifies it, and refines it in parallel |
  | `summarize` | Summarizes text |
  | `qa` | Answers questions with RAG over a vector store |
  | `flight_booking` | Searches flights and books them through a ReAct tool-calling loop |
  | `research_assistant` | Searches and researches papers on arXiv |
- **Human-in-the-loop**: the graph pauses for approval before sending an email or confirming a booking.
- **Resilience**: retries, fallbacks, and a maximum retry limit on agent steps.
- **Durable workflows**: PostgreSQL-backed LangGraph checkpoints let an interrupted workflow resume after a server restart.
- **Multi-user**: registration and login with JWT authentication; every user's conversations and messages are stored in PostgreSQL.
- **Admin panel**: view all users, all conversations, and the per-node execution trace for every chat turn.
- **One-command setup**: the full stack runs with Docker Compose.

---

## System Design

### High-level architecture

![High-level graph](docs/images/high-level.png)

1. **Orchestrator**: a single LLM call that breaks the user message into zero or more subtasks, each tagged with a worker.
2. **Dispatch (`Send`)**: each subtask is sent to its worker node or subgraph, and all of them run in parallel.
3. **Workers**: seven specialists (see the table above), each implemented as a node or a subgraph.
4. **Aggregator**: merges every worker's result into one clear reply. If the orchestrator produces no subtasks, it goes straight to the aggregator.

### Agent workflow

```text
user message
    │
    ▼
orchestrator ──► subtasks tagged by worker
    │
    ├──► email_classify ─┐
    ├──► email_write ────┤
    ├──► extract_info ───┤
    ├──► summarize ──────┼──► aggregator ──► final reply
    ├──► qa ─────────────┤
    ├──► flight_booking ─┤
    └──► research ───────┘
```

### Worker subgraphs

Three workers are full subgraphs with their own control flow.

#### Email writing: Evaluator-Optimizer with human review

![Email write subgraph](docs/images/email-write-subgraph.png)

`draft_email` writes a draft, `evaluate_email` critiques it, and the loop repeats until the draft passes. `human_review` then pauses the graph so the user can **approve**, **request changes** (which sends the flow back to drafting), or **reject**. Only an approved draft reaches `finalize`.

#### Information extraction: classify, then refine in parallel

![Extract info subgraph](docs/images/extract-info-subgraph.png)

`extract_and_classify` pulls items out of the text and routes each one by category. The matching refiners (`refine_business`, `refine_medical`, `refine_meeting`, `refine_social`) run in parallel, and `extract_join` collects the results.

#### Flight booking: ReAct tool loop with confirmation

![Flight booking subgraph](docs/images/flight-booking-subgraph.png)

The `agent` node reasons about the request and calls tools (flight search and related lookups). It loops between `agent` and `tools` until it has what it needs, then `finalize` prepares the booking. **Confirmation by the user is required before a flight is actually booked.**

### Human-in-the-loop and persistence

Two workers can **pause the whole graph** and hand control back to the user:

| Worker | User decision |
|---|---|
| `email_write` | Approve, request changes, or reject the drafted email |
| `flight_booking` | Confirm or cancel before booking |

When a pause happens, the chat response includes a `pending_interrupt` field, and the frontend renders the choices as buttons. The user's decision is sent to `POST /chat/resume`, and the graph continues from where it stopped.

Because LangGraph checkpoints are stored in PostgreSQL, a paused workflow **survives a server restart**: the user can come back later and resume exactly where they left off.

### Application architecture

The backend follows a layered design:

```text
React frontend
      │  REST (JWT)
      ▼
Controllers  ──►  Services  ──►  Repositories  ──►  PostgreSQL
                     │                                   ▲
                     ▼                                   │
              LangGraph agent  ──── checkpoints ─────────┘
```

| Layer | Responsibility |
|---|---|
| Controllers | HTTP endpoints and request validation |
| Services | Business logic, including running the graph and resuming interrupts |
| Repositories | Database access |
| Models | SQLAlchemy ORM models (users, conversations, messages, node-execution logs) |
| Agent | LangGraph graph, workers, tools, memory, and checkpointer |

PostgreSQL holds two kinds of data: application data (users, conversations, messages, execution logs) and LangGraph checkpoints (interrupt and resume state).

---

## Screenshots

### Parallel multi-agent chat

A single Arabic message asks for flight options, an apology email, and a reminder. The orchestrator splits it across three workers (`flight_booking_worker`, `extract_info_worker`, `email_write_worker`), and the aggregator merges the results into one reply. The **nodes fired** row under each reply shows which graph nodes ran.

![Parallel multi-agent chat](docs/screenshots/chat-ui.png)

### Human approval and information extraction

| Human-in-the-loop email review | Information extraction |
|:---:|:---:|
| ![Email approval](docs/screenshots/approval.png) | ![Information extraction](docs/screenshots/extract-info.png) |
| The graph pauses on a drafted email until the user approves, requests changes, or rejects it. | Four items extracted from a free-form note by the `extract_info_worker`. |

### Memory Q&A in Egyptian Arabic

Details mentioned earlier in the conversation are extracted, and a later question is answered by the `qa_worker`.

![Memory Q&A](docs/screenshots/qa.png)

---

## Tech Stack

| Area | Technologies |
|---|---|
| Agents | Python, LangChain, LangGraph |
| LLM and embeddings | Google Gemini |
| Backend | FastAPI, SQLAlchemy, JWT authentication |
| Frontend | React |
| Database | PostgreSQL (app data and LangGraph checkpoints) |
| Deployment | Docker, Docker Compose |

---

## Project Structure

```text
.
├── backend/                FastAPI application and LangGraph agents
│   └── app/
│       ├── agent/          Graph, workers, tools, memory, and checkpoints
│       ├── controllers/    HTTP endpoints
│       ├── services/       Application business logic
│       ├── repositories/   Database access layer
│       └── models/         SQLAlchemy models
├── frontend/               React chat and admin interface
├── docs/
│   ├── images/             Architecture and subgraph diagrams
│   └── screenshots/        App screenshots
├── docker-compose.yml      Full local stack
└── .env.example            Environment-variable template
```

---

## Getting Started

### Option 1: Docker (recommended)

1. Copy the environment file and add your Gemini API key:

   ```bash
   cp .env.example .env
   # edit .env and set GEMINI_API_KEY=...
   ```

2. Build and run everything:

   ```bash
   docker compose up --build
   ```

3. Open the app:
   - Frontend: <http://localhost:5173>
   - API docs (Swagger): <http://localhost:8000/docs>

4. Register a normal account from the UI, or register an **admin** account by entering the value of `ADMIN_REGISTRATION_CODE` from your `.env` in the "Admin code" field.

Postgres data (users, conversations, messages, node-execution logs, and LangGraph checkpoints) is stored in the `postgres_data` Docker volume, so it persists across restarts.

### Option 2: Run locally without Docker

**Backend**

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export $(cat ../.env | xargs)    # or set the variables manually
uvicorn app.main:app --reload
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

---

## Environment Variables

See [`.env.example`](.env.example) for the full list. The important ones:

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Google Gemini API key used by every LLM and embedding call |
| `SECRET_KEY` | JWT signing secret. Change it in production |
| `ADMIN_REGISTRATION_CODE` | Shared secret that grants admin rights at registration |
| `DATABASE_URL` | App database (users, conversations, messages, logs) |
| `CHECKPOINTER_DATABASE_URL` | LangGraph checkpoint store (interrupt and resume state) |

---

## Admin Panel

Users registered with the correct admin code can open **Admin panel** from the sidebar to see:

- every user and how many conversations they have;
- every conversation across all users;
- for each conversation, the full **node-execution trace**: which graph node fired, in what order, and what it produced.

The trace makes it easy to debug and evaluate agent behavior turn by turn.

---