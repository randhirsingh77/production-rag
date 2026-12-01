# Client

The front end for the RAG system — a React + Vite app with two views: an ask box for questioning the documents, and a quality dashboard for watching the system measure itself.

## Views

**Ask** — I type a question, it goes to `POST /ask`, and I get back an answer with its citations (document + section), the per-stage latencies, and a thumbs up / thumbs down to send feedback (`POST /feedback`). Answers come only from the indexed project docs, with citations — or a plain refusal when the docs don't contain the answer.

**Quality dashboard** — the measurement loop, shown live:

- **Pipeline** — per-stage latency (p95) from live traces, plus totals: traces, refusals, tokens.
- **Nightly evaluation** — the latest eval run's scores (recall@10, faithfulness, groundedness, abstention, p95 latency) over the 100-question golden set.
- **30-day trend** — a chart of recall@10, faithfulness and groundedness across nightly eval runs. It appears after a few runs have accumulated.
- **Failure cases** — eval failures auto-classified (low recall / hallucination / packing / stale), with the question and source.

Every number on the dashboard comes from a trace or an eval run — nothing is made up.

## Talking to the server

All API calls go through `src/api.ts`, which uses `VITE_API_BASE` and defaults to `/api` when it's unset. In dev, Vite forwards `/api` to the server on `localhost:8787` (see `vite.config.ts`), so the client just works against a local server. For anything else, copy `client/.env.example` to `client/.env` and set `VITE_API_BASE` there.

## Run it

```bash
cd client
npm install
npm run dev      # UI on :5173
```

The server needs to be running too (see the root README — API on `:8787`).

| Script | What it does |
| --- | --- |
| `npm run dev` | Vite dev server on port 5173 |
| `npm run build` | Typecheck (`tsc -b`) then production build |
| `npm run preview` | Serve the production build locally |

## Stack

React 18 + Vite 6, TypeScript throughout. No component library — plain CSS in `src/styles.css`.
