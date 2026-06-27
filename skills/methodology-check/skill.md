---
name: methodology-check
description: Check methodology, validate research design, check validity, assess methodology, find threats to validity, is my methodology sound, methodology review.
---

# methodology-check

Validates research methodology against established validity frameworks. Dispatches methodology-checker agent.

## When to use

Trigger: "check methodology", "validate research design", "is my methodology sound", "find threats to validity", called by `pre-supervisor` and `submission-prep` workflows.

## Steps

1. Read methodology section. Accept: file path in `drafts/` or `output/temp/`, or glob `output/temp/thesis-methodology-*.md` for most recent by timestamp.
2. Read `CLAUDE.md` for: research design type, RQs.
3. Dispatch methodology-checker agent with: `methodology_text`, `research_design`, `rqs`.
4. Receive validity report.
5. Save to `output/temp/methodcheck-{YYYYMMDDHHmm}.md`.
6. Pass through final-reviewer.
7. Deliver report. Highlight: WEAK dimensions and reviewer questions.

## Notes

- Does not modify the draft — report only.
- Runs once per full methodology read (not parallel — needs full context).
