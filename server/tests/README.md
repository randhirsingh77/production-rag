# Server tests

I keep the server's unit tests in this folder. They cover the pure pieces of
the pipeline — the parts that should behave the same way every time, with no
database, no network and no API keys involved — so I can run them on every
change and know quickly if I broke something basic.

## Running them

From `server/`:

```bash
npm test
```

That runs `vitest run` (see `server/package.json`). The suite is 18 tests
across two files.

## Files

- `chunk.test.ts` — the ingest side, 4 tests. It checks that
  `parseSections` (`src/ingest/parse.ts`) tracks heading paths, that
  `splitBlocks` (`src/ingest/chunk.ts`) keeps markdown tables and fenced
  code blocks atomic instead of splitting them apart, and that
  `chunkSections` produces chunks that each carry a section path and a
  token count.
- `pipeline.test.ts` — the retrieval, generation and eval side, 14 tests.
  It checks that `rrfFuse` (`src/retrieval/search.ts`) rewards chunks ranked
  by both the dense and sparse lists; that `verifyCitations`,
  `citationCoverage` and `splitClaims` (`src/generation/citations.ts`)
  accept valid `[S#]` citations, reject invented ones and reject answers
  with no citations at all; that `evidenceStrength`
  (`src/generation/refusal.ts`) refuses when nothing was retrieved or the
  rerank score is weak, and attempts an answer when the evidence is strong;
  that the eval score helpers (`src/eval/score.ts`) compute `recallAtK`,
  `pairedDiffs` and `p95` correctly; and that `classifyRetrieval`
  (`src/eval/miner.ts`) labels a missing gold chunk as `low_recall`, a
  retrieved-but-unpacked one as `packing`, and returns null when the gold
  chunk reached the prompt.

These tests are about correctness of the building blocks. Whether the whole
system answers well is measured separately against the golden question set
in `eval/` — see that folder's README.
