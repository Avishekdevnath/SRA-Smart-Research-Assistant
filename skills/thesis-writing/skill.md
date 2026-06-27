---
name: thesis-writing
description: Write thesis section, draft chapter, revise section, write introduction, write methodology, write results, write discussion, write conclusion, write abstract, edit draft, outline thesis.
---

# thesis-writing

Drafts or revises LaTeX/Markdown thesis sections. Handles all sections except literature review (use literature-review skill for that).

## When to use

Trigger: "write [section]", "draft [section]", "revise [section]", "outline thesis", "write introduction", "write methodology chapter", "write results section", "write discussion", "write conclusion", "write abstract".

## Sections handled

| Section | Content |
|---------|---------|
| introduction | Background, motivation, RQs, contribution, thesis structure |
| methodology | Research design, data collection, methods, justification |
| results | Findings, figures, tables — facts only, no interpretation |
| discussion | Interpretation, implications, comparison to prior work, limitations |
| conclusion | Summary, contributions, future work |
| abstract | 200–300 words: background, gap, method, findings, contribution |
| outline | Full thesis structure with section titles and 1-line descriptions |

## Steps

1. Read `CLAUDE.md`: topic, RQs, supervisor, style (LaTeX/Markdown), citation style, voice, template.
2. Load existing draft if provided (path in `drafts/` or `output/temp/`).
3. Load relevant notes from `notes/` (glob all, filter by RQ relevance tags).
4. Load `reference/refs.bib` for available citation keys.

### Drafting new section

5. Outline the section (headings + 1-line purpose per heading).
6. Show outline to user. Ask: "Proceed with this structure? (yes / adjust)"
7. Draft full section following the outline:
   - Match voice from CLAUDE.md (formal academic, third person by default)
   - Insert `\cite{key}` for every factual claim — use keys from refs.bib only
   - For figures: insert `\includegraphics{reference/figures/{filename}}` placeholder with caption
   - For LaTeX: wrap in appropriate `\section{}` / `\subsection{}`
8. Save to `output/temp/thesis-{section}-{YYYYMMDDHHmm}.md` (or `.tex` if LaTeX format)
9. Pass to final-reviewer.
10. Deliver with note: "Promote to output/final/ when satisfied. Move old version to archive/."

### Revising existing section

5. Diff the existing draft against: (a) feedback provided by user, (b) supervisor feedback from supervisor-log if mentioned.
6. Apply revisions. Track changes in a brief summary prepended to the output.
7. Save revised version to `output/temp/thesis-{section}-{YYYYMMDDHHmm}.md`
8. Pass to final-reviewer.
9. Deliver. Old version: remind user to move to `archive/` if superseded.

## Voice and style rules

- Never use first person ("I", "we") unless CLAUDE.md specifies it.
- No contractions.
- Hedging language for uncertain claims: "appears to", "suggests", "may indicate".
- Bold claims require `\cite{}` — no exceptions.
- Do not pad. Every sentence must earn its place.

## Error handling

- Citation key not in refs.bib: insert `\cite{??}` with comment `% MISSING CITATION — add via citation-manager`.
- Figure path does not exist: insert placeholder `\includegraphics{reference/figures/MISSING-{description}}` with comment.
- No notes in notes/: draft from CLAUDE.md context only — flag all claims as `[NEEDS CITATION]`.
