---
name: paper-digest
description: Digest this paper, read this PDF, analyze this paper, process paper, extract notes from paper, add figure to note, supplement figure screenshot. Converts one or many PDFs into structured research notes.
---

# paper-digest

Converts PDFs into structured research notes in `notes/`. For a single PDF, runs inline. For multiple PDFs, dispatches paper-reader agents in parallel.

## When to use

Trigger: "digest this paper", "read this PDF", PDF file dropped into conversation, "process these papers", multiple PDFs provided.

## Steps

### Single PDF

1. Confirm PDF path exists in `papers/`. If user dropped a file, move it to `papers/` first.
2. Call citation-manager to add/find the citation → get BibTeX key.
3. Dispatch paper-reader agent with: `pdf_path`, `rqs` (from CLAUDE.md), `citation_key`.
4. Pass paper-reader output through final-reviewer (checks: no fabricated quotes, page numbers present, RQ relevance noted).
5. If PASS: confirm "Note saved to notes/{slug}.md — citation key: {key}".
6. If FAIL after retry: deliver note with issues prepended.

### Multiple PDFs

1. For each PDF: confirm path exists in `papers/`.
2. Call citation-manager for each PDF to get keys.
3. Dispatch one paper-reader agent per PDF in parallel.
4. Collect all notes. Run final-reviewer on each.
5. Report summary: "Digested {N} papers. Notes in notes/. Issues: {list any FAILs}."

### Supplement a figure (add screenshot to existing note)

Triggered by: "add figure N to [note-slug]", image/screenshot dropped alongside a note reference.

1. Read the target note at `notes/{slug}.md`.
2. Find the matching row in the `## Figures` table (by figure number).
3. Read the dropped image file using the Read tool (multimodal — supports PNG/JPG natively).
4. Describe the figure content: what type of chart/diagram it is, axes, legend, key values, trend shown, what it proves or illustrates.
5. Append a `### Figure N: {caption}` subsection after the Figures table:

```markdown
### Figure N: {caption from table}
**Type:** {bar chart / line graph / architecture diagram / flowchart / scatter plot / etc.}
**Key content:** {2–4 sentences describing what the figure shows — axes, values, trend, takeaway}
**Relevance:** {one sentence on what this figure means for RQ{N}}
**Screenshot:** {image filename}
```

6. Update the Figures table row: mark Extractable as `SCREENSHOT ADDED`.
7. Update the warning count at end of note. If all figures now have descriptions, remove the ⚠ warning.
8. Confirm: "Figure N description added to notes/{slug}.md."

## Output location

All notes → `notes/{slug}.md`

## Error handling

- PDF not in `papers/`: ask user to move it there first, or offer to copy it.
- citation-manager cannot find DOI: proceed with `citation_key: "TBC"` — remind user to add citation manually.
