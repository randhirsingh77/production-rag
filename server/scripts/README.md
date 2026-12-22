# Server scripts

These are my development scripts — the checks I run to prove the pipeline
works end to end without any external services. They are not part of the
running server; the npm scripts for that are in [`../README.md`](../README.md).

None of them needs an API key. They use the deterministic offline dev
embedder, so what they prove is that the wiring is correct — ingest,
retrieval, eval, the HTTP API — not production answer quality. Real quality
numbers come from running the same eval with the Gemini embedder.

## Run them

From the `server/` folder, after `npm install`:

```bash
npx tsx scripts/dev-integration.ts
npx tsx scripts/dev-smoke.ts
npx tsx scripts/demo-experiments.ts
```

Each one boots its own throwaway Postgres (see `pg-boot.ts` below), points
`DATABASE_URL` at it, and stops it when it finishes. Nothing touches my real
database.

## The scripts

### `dev-integration.ts`

My end-to-end wiring check on a real Postgres: it ingests the corpus, then
runs the full golden-set eval, and prints the result as a clearly labelled
DEV baseline. If migrate → ingest → retrieve → eval works here, the pipeline
is connected properly.

### `dev-smoke.ts`

Boots the real Express server on port 8799 against a throwaway Postgres and
exercises it over HTTP: `/health`, `/ingest`, `/eval/run`,
`/metrics/overview`, `/metrics/failures`, `/ask` and `/feedback`. The `/ask`
check uses an unanswerable question on purpose — generation needs
`GEMINI_API_KEY`, so this script verifies the refusal path, and answerable
questions are covered by the eval harness's retrieval scoring instead.

### `demo-experiments.ts`

Runs the demo-mode experiment ladder over the 100-question golden set, with
no API keys: dense-only retrieval, BM25-only retrieval, hybrid (RRF), and
hybrid with smaller chunks (300 vs 420 tokens). Each run is a real eval run
on the dev embedder — the numbers are for comparing configurations against
each other, not for claiming production quality. It also captures sample
Q&A through the full ask pipeline and writes the results to
`DEMO_RESULTS.json` in the repo root.

### `pg-boot.ts`

The shared helper the other three use: it boots a throwaway Postgres from
the embedded binaries (`embedded-postgres`, a dev dependency) on port
54399, with its data and socket under `/tmp`, and hands back a connection
URL plus a `stop()` that shuts it down and cleans up. It runs Postgres as
the `postgres` system user, so this is a Linux setup — it is a local
development tool, not something the deployed server uses.
