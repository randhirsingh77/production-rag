# Evaluation set

I keep the golden set I score this system against in this folder. The corpus
is my own project documentation, so I can judge every expected answer myself
instead of trusting a benchmark built for someone else's documents.

## Files

- `golden_core_100.jsonl` — the core set: 100 questions, one JSON object per
  line.
- `GOLDEN_SET.md` — my notes on how the set was built and verified, plus the
  full question list.
- `drafts/` — per-document draft question sets (`foodie.json`, `lms.json`,
  `personal-ai.json`, `portfolio.json`). These are drafts I worked from, not
  the core set — nothing scores against them.

## Composition

The 100 questions split by type:

| Type | Count | What it tests |
| --- | --- | --- |
| simple | 52 | One fact from one passage |
| reasoning | 24 | Combining two facts, or explaining why/how |
| multihop | 12 | Facts from two different sections |
| unanswerable | 12 | Not in the documents — the correct behaviour is refusal |

There are 25 questions per source document. A smoke subset of 25, flagged in
the JSONL, runs on every change during development; the full 100 is the core
anchor set.

Each line carries `id`, `question`, `type`, `tier`, a `smoke` flag,
`source_doc`, `gold_quote` and `reference_answer`. For answerable questions
the `gold_quote` is the exact passage containing the answer, copied from the
source document, and the reference answer restates only what that quote
contains.

## Running it

The server reads the set from `EVAL_SET`, which defaults to
`<repo root>/eval/golden_core_100.jsonl`:

```bash
cd server
npm run eval            # full core set
npm run eval -- --smoke # 25-question smoke subset
```

I do not hard-code quality numbers here — the system produces them itself on
each run and shows them on its dashboard.
