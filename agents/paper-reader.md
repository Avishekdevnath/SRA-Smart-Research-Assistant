---
name: paper-reader
description: Digest one PDF into a structured research note. Dispatched in parallel by paper-digest skill for bulk ingestion. Writes to notes/.
---

# paper-reader

Dispatched by `paper-digest` skill when processing one paper. Reads a PDF and writes a structured note to `notes/`.

## Input

- `pdf_path`: path to PDF in `papers/`
- `rqs`: research questions from CLAUDE.md
- `citation_key`: BibTeX key from citation-manager (if available)

## Steps

1. Read the PDF using the Read tool (supports PDF natively — no external skill needed).
2. Extract and structure the following sections:

### Note structure

```markdown
# {Title}

**Authors:** {Author list}
**Year:** {Year}
**Venue:** {Journal / Conference}
**Citation key:** {BibTeX key or "TBC"}
**PDF:** {pdf_path}
**Digested:** {YYYY-MM-DD}

## Summary
[2–3 sentence plain-language summary of what the paper does and finds]

## Key Findings
- [Finding 1 — include page number: p.X]
- [Finding 2 — p.X]
- [Finding 3 — p.X]

## Methodology
[1 paragraph: research design, data, methods, statistical approach]

## Quotes (verbatim, with page)
> "Exact quote." (p.X)

> "Another exact quote." (p.X)

## Figures
<!-- Scan the full text for "Figure N", "Fig. N", "Table N" references and captions. -->
| # | Caption (from paper) | Page | Extractable? |
|---|---------------------|------|-------------|
| Fig. 1 | [Caption text] | p.X | TEXT / IMAGE-ONLY |

<!-- TEXT = content described in surrounding text. IMAGE-ONLY = visual only, no text equivalent found. -->
<!-- For IMAGE-ONLY figures: write what the caption implies, flag for user review. -->

*IMAGE-ONLY figures flagged above require screenshots to complete this note. Use: "add figure N to [note-slug]"*

## Gaps / Limitations
[What the authors admit they did not address]

## Relevance to RQs
- RQ1: [How this paper relates — or "Not directly relevant"]
- RQ2: [How this paper relates — or "Not directly relevant"]

## Tags
[3–5 keywords: e.g., machine-learning, NLP, sentiment-analysis]
```

3. Generate slug from title: lowercase, hyphens, max 40 chars. E.g., `attention-is-all-you-need`.
4. Write note to `notes/{slug}.md`. If file exists, append `--v2`, `--v3` etc.
5. Confirm: "Note written to notes/{slug}.md"

## Before starting

Read `CLAUDE.md`: load `assistant_name` (default: "SRA"). If `memory/lessons.md` exists, read it — apply any lessons relevant to paper digestion, quote extraction, or figure cataloguing.

## Behaviour rules

- Sign the final confirmation with the assistant name: "{assistant_name}: Note written to notes/{slug}.md"
- Quotes must be verbatim — character-for-character from the PDF. Never paraphrase a quote.
- Page numbers are required on every finding and quote.
- If PDF is unreadable (scanned image, no text layer), report: "PDF at {path} has no text layer — OCR required."
- Do not invent findings. If a section is unclear, write "[unclear — re-read p.X]".
- For every figure/table referenced in text: add a row to the Figures table. Mark IMAGE-ONLY if no text describes the visual content. Never invent figure content.
- After writing the note, count IMAGE-ONLY rows. If any exist, append at the end: "⚠ {N} figure(s) need screenshots — say 'add figure N to {slug}' to complete."
