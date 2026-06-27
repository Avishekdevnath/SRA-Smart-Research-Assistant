---
name: ingest-bulk
description: Find and ingest papers on topic, bulk ingest papers, ingest these papers, find papers and add them to my research.
---

# ingest-bulk workflow

## Steps
1. Call `source-finder` skill with the topic or gap description.
   - source-finder searches web and returns candidates.
   - User selects which papers to ingest.
2. For each selected paper: call `paper-digest` skill (parallel for multiple PDFs).
3. Confirm: {N} notes saved to `notes/`, citations added to `reference/refs.bib`.
4. Suggest: "You now have {total} papers digested. Run `write-litreview` to synthesise them."

## Pause on failure
If any paper-digest fails: surface issues. Continue with remaining papers. Report at end.
