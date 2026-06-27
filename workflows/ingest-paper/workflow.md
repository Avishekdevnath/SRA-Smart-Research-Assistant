---
name: ingest-paper
description: Ingest this paper, process this PDF, add this paper to my research, read and add this paper.
---

# ingest-paper workflow

## Steps
1. Call `paper-digest` skill with the provided PDF path.
   - paper-digest dispatches paper-reader agent and calls citation-manager.
2. Confirm: note saved to `notes/`, citation added to `reference/refs.bib`.
3. Suggest: "Run `write-litreview` or `find-gap` when you have enough papers ingested."

## Pause on failure
If paper-digest FAIL (after final-reviewer retry): surface issues to user. Do not proceed.
