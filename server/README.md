# Server

This is the Express + Postgres API behind the whole system — it ingests my documents, answers questions against them, and measures how well it does. The client is only a thin UI on top of it; everything in the pipeline lives here.

## Run it

```bash
cd server
cp .env.example .env   # set DATABASE_URL (+ GEMINI_API_KEY for real answers)
npm install
npm run migrate        # create the tables (pgvector + full-text)
npm run ingest         # chunk + embed the corpus into Postgres
npm run dev            # API on :8787
```

Without `GEMINI_API_KEY` the server runs in dev mode: a deterministic offline embedder, retrieval-only eval, and the refusal path fully active. It never pretends to give a real answer.

## Endpoints

| Method & path | What it does |
| --- | --- |
| `GET /health` | Checks the database (`SELECT 1`) and reports the provider status. Answers 503 when the database is down. |
| `POST /ask` | Ask a question (3–1000 characters). Returns a grounded answer with citations — or a plain refusal when my documents don't contain the answer. |
| `POST /ingest` | Re-ingest the corpus. Admin only: send the token from `ADMIN_TOKEN` in an `x-admin-token` header. Pass `{"force": true}` to re-ingest everything. |
| `POST /feedback` | Record a rating for an answer: `{"traceId": "...", "rating": 1 \| -1, "note": "..."}`. This is what feeds the Quality dashboard. |
| `GET /metrics/overview` | The headline numbers — recall, faithfulness, groundedness, abstention accuracy, latency. |
| `GET /metrics/trend?days=30` | The same numbers over time, for the dashboard trend chart. |
| `GET /metrics/failures?limit=50` | Recent failing questions, with their failure class. |
| `POST /eval/run` | Run the golden-set eval. Admin only (`x-admin-token`); pass `{"smoke": true}` for the 25-question smoke subset. |

The app listens on `PORT` (default 8787) and runs migrations on startup, so `npm run dev` is enough once the database exists.

## Scripts

| Script | What it runs |
| --- | --- |
| `npm run dev` | `tsx watch src/api/server.ts` — the API with reload |
| `npm run start` | `tsx src/api/server.ts` — the API, no reload |
| `npm run migrate` | `tsx src/db/migrate.ts` — create/upgrade the tables |
| `npm run ingest` | `tsx src/ingest/ingest.ts` — ingest the corpus once |
| `npm run eval` | `tsx src/eval/run.ts` — the golden-set eval harness |
| `npm test` | `vitest run` — unit tests |
| `npm run typecheck` | `tsc --noEmit` |

## Configuration

All settings live in `server/.env.example`, and the root `README.md` explains each one in its Configuration table — I don't repeat the list here. The two that matter most: `DATABASE_URL` is required, and `PORT` defaults to 8787.

## How the pieces fit

- `src/api/` — the Express app and the ask pipeline.
- `src/ingest/` — parser, structural chunker, contextual prefixes, ingest pipeline.
- `src/retrieval/` — hybrid search (dense + BM25 + RRF), rerank, context packing.
- `src/generation/` — grounded prompt, citation verifier, evidence gate (refusal).
- `src/eval/` — golden-set runner, scoring, LLM judge, failure miner.
- `src/observability/` — traces, spans, dashboard metrics.
- `src/providers/` — Gemini, Groq failover, Jina/Cohere rerankers, dev embedder.
- `src/db/` — Postgres pool, migrations, schema, store.

In development the client forwards its `/api` calls to this server on `localhost:8787` (see `client/vite.config.ts`), so I run both and the UI just works.
