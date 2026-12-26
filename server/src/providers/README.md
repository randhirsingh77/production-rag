# Providers

This is where I keep every outside model service behind a small interface, so
the rest of the server never talks to a vendor API directly. Ingest, search,
generation and eval all ask this module for an embedder, a generator or a
reranker, and `index.ts` decides which implementation they get based on which
keys I have configured.

## The interfaces

`types.ts` defines the three shapes everything else depends on. An `Embedder`
turns a list of texts into vectors and reports its name and dimension. A
`Generator` takes a prompt and returns the text plus the input and output token
counts, so usage stays visible. A `Reranker` takes a query and a list of
documents and returns one relevance score per document, in the same order.
There is also a small `withTimeout` helper here, so no provider call can hang
forever — each implementation gives its request a fixed time budget.

## Which provider runs

`index.ts` is the only place that reads the keys and picks. The rules are
simple:

- **Embedder** — Gemini when `GEMINI_API_KEY` is set, otherwise the offline
  dev embedder described below.
- **Generator** — Gemini, using the model from my config. There is no offline
  fallback for generation, so without a Gemini key this throws a clear error
  instead of pretending to answer.
- **Judge** — the same Gemini generator pointed at the judge model from config,
  which the eval code uses to grade answers.
- **Reranker** — Jina when `JINA_API_KEY` is set, else Cohere when
  `COHERE_API_KEY` is set, else `null`. A `null` reranker is a normal state:
  the pipeline just keeps the fused search order.

`providerStatus()` reports which of these are active, which is what the health
and metrics side shows.

## Failover

`getGeneratorWithFailover()` wraps the Gemini generator: if a call fails and I
have configured `GROQ_API_KEY`, the same prompt is retried on Groq
(`llama-3.3-70b-versatile`) and the failure is logged. Without a Groq key the
wrapper is skipped and the plain Gemini generator is returned, so failover is
purely opt-in. The wrapper exposes the same `Generator` interface, so callers
cannot tell the difference except in the reported name.

## The implementations

- `gemini.ts` — the main provider. `GeminiEmbedder` sends texts to Gemini's
  batch embedding endpoint in batches of 100, at the dimension from config.
  `GeminiGenerator` calls the generate endpoint with a low default temperature
  and returns the token counts from the response metadata.
- `groq.ts` — the failover generator only. It speaks Groq's
  OpenAI-compatible chat endpoint with the same prompt and options, and returns
  the same result shape, token counts included.
- `rerank.ts` — `JinaReranker` (`jina-reranker-v2-base-multilingual`) and
  `CohereReranker` (`rerank-v3.5`). Both ask for a score for every document
  they are given and map the results back to input order, filling any missing
  slot with 0.
- `dev-embedder.ts` — a deterministic offline embedder for development and
  tests only. It hashes word unigrams and bigrams into a fixed-size vector, so
  it captures exact-term overlap, not meaning. It lets me run the whole
  pipeline with no keys at all, but it is not a substitute for real embeddings.

## Keys

Keys are read from the server config, never hardcoded, and each implementation
throws a plain "not configured" error if its key is missing when it is called.
The variable names and defaults are listed in `server/.env.example` and the
Configuration table in the root README.
