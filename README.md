# AI Service Desk Agent

**A local AI service desk: it reads each support ticket, proposes a fix, and asks a person when unsure.**

<p align="center">Python 3.12, FastAPI, RabbitMQ, Postgres + pgvector, Ollama · prototype · private · <a href="#run-it-locally">Run it locally</a></p>

<p align="center">
  <a href="https://github.com/latczar/agentic-qa-sd/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/latczar/agentic-qa-sd/actions/workflows/ci.yml/badge.svg"></a>
</p>

<p align="center">
  <img src="docs/screenshots/01-overseer-floor.png" width="24%" alt="The overseer: tickets moving through the pipeline, with the ones that need a person in a drawer beside it">
  <img src="docs/screenshots/02-console-pipeline.png" width="24%" alt="The console's Pipeline tab: service health and how many tickets sit in each queue">
  <img src="docs/screenshots/03-overseer-team.png" width="24%" alt="The overseer's Team tab: each part of the system labelled as a person, AI agent, tool, bot or automation">
  <img src="docs/screenshots/04-overseer-routines.png" width="24%" alt="The overseer's Routines tab: each routine judged by the traces it leaves">
</p>

## Why it exists

Most "AI help desk" demos call a model and print the answer. Real support needs more than that: work that survives a crash, answers grounded in your own help articles, and a person in charge of anything risky or uncertain. This project shows those patterns end to end on one laptop, with no paid APIs, no cloud services and no API keys.

## What it does

- **Takes tickets** from a web form, the API or (optionally) a Telegram chat, and queues them on RabbitMQ with retries, backoff and a dead-letter queue.
- **Finds the relevant help articles** with a similarity search over pgvector, through a small MCP server with three narrow tools: the only data access the model gets.
- **Asks a local model for a proposal** (`qwen2.5:7b-instruct` in Ollama) and checks its JSON against a strict schema, retrying with the error fed back.
- **Decides in plain code whether a person must look**: sensitive topics, no cited article, confidence below 0.85, critical priority or signs of prompt injection all go to a human.
- **Lets a person approve, handle it themselves, reject, or correct the agent** and send the ticket round again, from the console, the overseer page or Telegram. Every step is written to an audit log.
- **Measures itself** with a 40-case evaluation set and a 12-attack prompt-injection set, rather than by eye.

## How it fits together

```mermaid
flowchart LR
  U[Browser / Telegram bot] -->|HTTP| API[FastAPI API + UI]
  API --> PG[(Postgres + pgvector)]
  API -->|publish| MQ[RabbitMQ]
  MQ --> W[Worker]
  W -->|retrieve| MCP[MCP server]
  MCP --> PG
  W -->|prompt| OL[Ollama on host]
  W --> PG
  W -->|webhook| N8N[n8n]
  N8N -->|HTTP| API
  W -->|progress events| MQ
```

The API stores each ticket, then publishes it to RabbitMQ. The worker retrieves articles through the MCP server, asks Ollama, runs the approval gate in `worker/app/rules.py` and writes the result. n8n only talks to the API over HTTP: it posts approval notices and chases tickets that wait too long. The overseer page shows the worker's progress live over server-sent events.

## Run it locally

1. **Prerequisites:** Docker with Compose, and [Ollama](https://ollama.com) running on the host. Pull the two models:
   ```bash
   ollama pull nomic-embed-text
   ollama pull qwen2.5:7b-instruct
   ```
2. **Env file:** `cp .env.example .env`. The defaults work for local use and hold no real secrets. It sets `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `POSTGRES_HOST_PORT` (5433), `N8N_HOST_PORT` (5679), `API_HOST_PORT` (8000), `RABBITMQ_USER`, `RABBITMQ_PASSWORD`, `OLLAMA_URL`, `EMBEDDING_MODEL` and `EMBEDDING_PROVIDER`. `TELEGRAM_BOT_TOKEN` and `TELEGRAM_ALLOWED_CHAT_IDS` are optional; leave them empty and the bot stays off.
3. **Start the stack** (Postgres, RabbitMQ, API, worker, MCP server, n8n):
   ```bash
   docker compose up --build
   ```
4. **Set up the database** with synthetic seed data and load the help articles:
   ```bash
   docker compose exec api alembic upgrade head
   docker compose exec api python -m app.seed
   docker compose exec api python -m app.ingest_knowledge
   ```
5. **Open** http://localhost:8000 for the console and http://localhost:8000/overseer for the live view. API docs are at `/docs`, RabbitMQ's management UI at http://localhost:15672, and n8n at http://localhost:5679 (import the workflows from `n8n/workflows/`).

For Telegram, follow the steps in `.env.example`, then run `docker compose --profile telegram up -d telegram-bot`.

**Tests.** The suites run against a real Postgres and RabbitMQ, with the model swapped for a fake, so no Ollama, MCP server or n8n is needed:

```bash
docker compose up -d postgres rabbitmq
cd api && pip install -r requirements.txt && pytest -m "not ollama"
cd worker && pip install -r requirements.txt && pytest
cd mcp_server && pip install -r requirements.txt && pytest
cd telegram_bot && pip install -r requirements.txt && pytest
```

The evaluation needs the real model: `python eval/run_eval.py --retrieval-only` (seconds) or `python eval/run_eval.py --out eval/results.md` (about 10 minutes). The injection run is `python eval/run_injection.py`.

## Where things are

| Folder | What lives there |
| --- | --- |
| `api/` | FastAPI app, routers, Alembic migrations, seed and ingestion scripts, and the console and overseer pages in `app/static/` |
| `worker/` | Queue consumer, orchestration, prompt builder and the approval gate (`app/rules.py`) |
| `mcp_server/` | MCP server with three tools: get a ticket, search the knowledge base, check a service's status |
| `telegram_bot/` | Optional long-polling Telegram bot that raises and decides tickets through the API |
| `shared/` | Models, database access, config, RabbitMQ set-up, retrieval and model clients used by every service |
| `knowledge/` | Help articles as markdown, one file per article |
| `n8n/workflows/` | Ticket approval, SLA chaser and error handler workflows, as JSON |
| `eval/` | Evaluation and prompt-injection datasets, runners and recorded results |
| `docs/` | Demo notes, screenshot script and images |

## Status and limits

A working prototype. The whole pipeline runs end to end on a laptop, and CI runs the four test suites on every push and pull request.

- There is no authentication: anyone who can reach port 8000 can watch and decide tickets.
- The sensitive-topic and injection checks are keyword lists. They lean towards human review, but fire too often on some wording and can be got round by rephrasing.
- A ticket stays `NEW` if RabbitMQ is down at the moment it is created; nothing retries it later.
- After the last SLA chase at 8 hours, nothing chases again.
- Escalation accuracy in the evaluation moves by several points between runs, because the model only reports a few confidence values and one of them sits on the threshold.
- Each open overseer tab holds a thread and a broker connection on the API: fine for a handful of viewers, not hundreds.
- Adding a Telegram user means editing `.env` and restarting.

## Docs

| I want to... | Read |
| --- | --- |
| Give a live demo | [docs/DEMO.md](docs/DEMO.md) (its screenshots show an older console) |
| See the latest evaluation numbers | [eval/results.md](eval/results.md) |
| See how the prompt-injection tests went | [eval/injection_results.md](eval/injection_results.md) |
| Regenerate the screenshots (it writes to `docs/media/`; copy them into `docs/screenshots/`) | [docs/capture_screenshots.py](docs/capture_screenshots.py) |

## How this was built

Written with AI assistance (Anthropic's Claude), directed and tested by Lattrell Caesar.

## More from latczar

| Project | What it is |
| --- | --- |
| [agentic-qa-tcm](https://github.com/latczar/agentic-qa-tcm) | AI-written Playwright tests, checked by real gates and human review. |
| [automation-architect](https://github.com/latczar/automation-architect) | Maps a manual process and flags which steps are safe to automate. |
| [doctor-outreach-demo](https://github.com/latczar/doctor-outreach-demo) | Doctor outreach pipeline with AI drafts and human approval. |
| [dturbanada-booking](https://github.com/latczar/dturbanada-booking) | Coach seat booking, QR tickets and staff tools for a Philippine operator. |
| [mintern](https://github.com/latczar/mintern) | AI marketing strategist that drafts posts and waits for your yes. |
| [remote-jobs-mvp](https://github.com/latczar/remote-jobs-mvp) | Remote job board showing which countries can apply, with proof. |

## Licence

Private. All rights reserved.
