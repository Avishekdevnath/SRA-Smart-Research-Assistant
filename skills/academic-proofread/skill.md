---
name: academic-proofread
description: Proofread, final polish, fix grammar, improve academic writing, check writing quality, fix language, improve readability, check consistency, natural phrasing.
---

# academic-proofread

Polishes thesis writing for grammar, academic register, document-level consistency, and natural phrasing. Does not challenge argument validity (use critical-review for that).

## When to use

Trigger: "proofread", "proofread [section]", "final polish", "fix grammar", "improve writing", "check consistency", called by `write-litreview` and `submission-prep` workflows.

## What to fix

Work through the draft in this order:

### 1. Grammar and mechanics
- Subject-verb agreement
- Tense consistency (past for completed studies, present for established facts)
- Article usage (a/an/the)
- Comma splices, run-ons, fragments
- Spelling (British or American English — follow CLAUDE.md; default British)

### 2. Academic register
- Remove contractions ("don't" → "do not")
- Remove informal language ("a lot of" → "numerous", "show" → "demonstrate")
- Remove first person unless CLAUDE.md permits it
- Strengthen hedging where appropriate: "clearly" → "the evidence suggests"
- Remove unsupported absolutes: "always", "never", "all" → qualified versions

### 3. Document-level consistency
- Terminology: check that the same concept uses the same term throughout (e.g., do not alternate between "deep learning" and "neural networks" unless the distinction is intentional)
- Notation: mathematical symbols and abbreviations defined once, used consistently
- Cross-references: `\ref{}` and `\cite{}` tags present where text says "as shown in Figure X" or "as discussed in Section Y"
- Narrative thread: does each paragraph end with a transition to the next? Does each section open by signposting what it covers?

### 4. Natural phrasing
- Identify sentences that are grammatically correct but awkward to read aloud
- Rewrite for rhythm: vary sentence length; avoid chains of 3+ long sentences
- Passive voice: reduce where it obscures agency; keep where convention requires it

## Steps

1. Read the draft.
2. Read CLAUDE.md for: English variant (British/American), voice, any style rules.
3. Apply all four categories of fixes above.
4. Prepend a brief change summary: what categories of issues were found and fixed.
5. Save to `output/temp/proofread-{slug}-{YYYYMMDDHHmm}.md`
6. Pass through final-reviewer.
7. Deliver. Remind user to diff against original before promoting to `output/final/`.

## Behaviour rules

- Do NOT change argument, add claims, or remove citations. Text changes only.
- Do NOT flag issues and leave them — fix them directly.
- If a sentence is fundamentally unclear (content is ambiguous, not just phrasing), flag with comment `% UNCLEAR — author clarification needed` rather than guessing intent.
- Track all changes: prepend `## Changes made` section listing types and count of edits.
