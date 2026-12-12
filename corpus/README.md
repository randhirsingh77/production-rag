# Corpus

This folder holds the documents I built this system over: my own project
documentation. I chose my own docs on purpose — I know exactly what is true in
them, so when the system answers, I can check its citations against work I
actually built instead of guessing whether a source was right.

Four documents, 1,485 lines in total:

| File | Lines | What it covers |
| --- | ---: | --- |
| `foodie.md` | 569 | My food delivery platform: the first audit and rebuild, responsive fixes, search, the orders backend, the React migration, role dashboards and live tracking, and deployment. |
| `lms.md` | 495 | My course-selling platform: access-control fixes, payment confirmation, verifiable certificates, quizzes, the redesign, proctored tests, live sessions, and video storage. |
| `personal-ai.md` | 348 | My personal AI voice assistant: how it is put together, how I verified it, and the second round of additions. |
| `portfolio.md` | 73 | My portfolio website: the first version, the redesign, the contact form, and the project case studies. |

## How ingestion uses this folder

`CORPUS_DIR` points here by default (`<repo root>/corpus`, set in
`server/src/config.ts`), so I can point the same pipeline at a different folder
without changing code.

When I run ingestion (`npm run ingest` from `server/`), it reads every
markdown file in the folder in sorted order — this README is the one
exception, it is documentation for the folder, not part of the corpus. Each
file gets a readable title (`foodie.md` becomes "Foodie — Food Delivery
Platform", and so on, in `server/src/ingest/ingest.ts`), is split into
sections by its headings, and those sections are chunked before embedding.
A document whose contents have not changed since the last run is skipped by
hash, so re-running ingestion after editing one file only re-embeds that file.

## Adding a document

I drop a new markdown file in this folder and run ingestion again. Headings
matter: they become the section paths attached to each chunk, which is what
the citations point back to, so a document with clear headings gives much
better answers than one long block of text. Adding a title for the new file
in `ingest.ts` is optional — without one, the file name is used.
