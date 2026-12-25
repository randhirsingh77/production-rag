# Ingest

This is where I turn my markdown documents into searchable chunks. Everything
the search side can find starts here, so I kept the flow simple and easy to
re-run: parse, chunk, add context, embed, store.

## The flow

`ingest.ts` is the entry point. I read every `.md` file in the corpus
directory (except its README), hash the file with SHA-256, and skip it if the
stored hash matches — unchanged documents cost nothing to re-ingest. When a
document has changed, I run it through the steps below and replace its chunks
in the store, so the index never holds a mix of old and new text. Each run
returns a small report per document: whether it was skipped, how many chunks
it produced, and its new version.

## Parse

`parse.ts` splits a markdown file into sections. A section is a heading path
plus the lines under it — for example, the document title followed by its
headings joined with `>`. I track headings up to level 4, so every chunk later
knows exactly which part of which document it came from. That path is what
citations point back to.

## Chunk

`chunk.ts` splits sections into chunks of about 420 tokens (I estimate tokens
roughly, at about four characters each). Small sections stay whole. Larger
ones split on paragraph boundaries, packing paragraphs up to the target size.
Fenced code blocks and tables are treated as single blocks and are never cut
in the middle; only an oversized block gets split by lines as a last resort.
Consecutive chunks share a small trailing overlap, so a thought that crosses a
boundary is still findable from either side.

## Context

A chunk on its own can lose where it belongs, so `context.ts` puts a short
prefix in front of each one before embedding. By default the prefix is
deterministic — built from the document title and section path — which is
free and reproducible. I can also switch on an LLM prefixer, which writes one
short sentence situating the chunk inside its document; that runs once at
ingest time and is stored with the chunk, not regenerated per search.

## Embed and store

I embed the prefixed text (not the bare chunk), then store each chunk with
its section path, original text, contextual text, embedding and token count.
Chunk ids are stable and readable — document name plus a padded index — which
makes debugging search results much easier.

## Running it

`ingest.ts` can also run directly from the command line. Two flags
change the behaviour: `--force` re-ingests even unchanged documents, and
`--llm-prefix` turns on the LLM-written context prefixes when a Gemini key is
configured.
