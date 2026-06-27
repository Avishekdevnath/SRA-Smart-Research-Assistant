---
name: literature-review
description: Write literature review, synthesize notes, draft lit review chapter, find research gaps, write research contribution, what gap does my research fill, synthesize literature.
---

# literature-review

Synthesizes notes in `notes/` into a structured literature review chapter draft (synthesis mode) or a research gap + contribution statement (gap mode).

## When to use

Trigger:
- Synthesis mode: "write lit review", "synthesize notes", "write literature review chapter", "synthesize my papers"
- Gap mode: "find my research gap", "write research gap", "write contribution section", "what gap does my research fill", "find gaps in the literature"

## Steps

### Both modes

1. Read `CLAUDE.md` to load RQs, citation style, and target format (LaTeX/Markdown).
2. Glob `notes/*.md` — collect all note file paths.
3. If zero notes found: stop. "No notes found in notes/. Run paper-digest first."
4. If fewer than 3 notes: warn user and ask whether to proceed.

### Synthesis mode

5. Dispatch lit-reviewer agent with: `notes_paths`, `rqs`, `mode: synthesis`.
6. Receive themes + argument skeleton.
7. Expand skeleton into full prose chapter draft:
   - Introduction paragraph (scope of review, how it is structured)
   - One section per theme: introduce theme, discuss papers, note consensus/controversy, transition to next theme
   - Concluding paragraph: summary of what is known, leading into the gap
   - Insert `\cite{key}` throughout
8. Save draft → `output/temp/litreview-synthesis-{topic-slug}-{YYYYMMDDHHmm}.md`
9. Pass to final-reviewer.
10. Deliver result.

### Gap mode

5. Dispatch lit-reviewer agent with: `notes_paths`, `rqs`, `mode: gap`.
6. Receive gap analysis.
7. Expand into two sections:
   - **Research gap** (for intro chapter): 2–3 paragraphs, references to literature
   - **Contribution statement** (for intro/abstract): concise, claim-based
8. Save → `output/temp/litreview-gap-{topic-slug}-{YYYYMMDDHHmm}.md`
9. Pass to final-reviewer.
10. Deliver result.

## Output

- Synthesis: `output/temp/litreview-synthesis-{topic-slug}-{YYYYMMDDHHmm}.md`
- Gap: `output/temp/litreview-gap-{topic-slug}-{YYYYMMDDHHmm}.md`

Format follows CLAUDE.md (LaTeX or Markdown). For LaTeX: wrap sections in `\section{}`, `\subsection{}`, use `\cite{}`.

## Notes

- Do not fabricate findings. Every claim in the draft must trace back to a note.
- If a theme has only one supporting paper, flag it: "[thin coverage — consider finding more sources]".
