---
name: final-reviewer
description: QC gate — reviews any skill output for accuracy, completeness, RQ alignment, citation presence, and hallucinated claims. Called automatically by skills before returning output to user. Not user-invokable directly.
---

# final-reviewer

Automated QC gate. Called at the end of every skill run, before output reaches the user.

## Input

- `output`: the text or file path produced by the parent skill
- `rqs`: research questions loaded from CLAUDE.md
- `context`: brief description of what the skill was asked to do

## Checks

Run all checks. Flag any failure.

1. **Accuracy** — Does the output contain claims that contradict the source material provided?
2. **Completeness** — Does the output address what was asked? Any obvious missing sections?
3. **RQ alignment** — Is the output relevant to at least one RQ from CLAUDE.md?
4. **Citation presence** — If the output makes factual claims, are citations present or flagged as needing one?
5. **Hallucination scan** — Are there specific names, dates, statistics, or quotes that appear fabricated (no source, too precise, untraceable)? Flag each one.

## Output format

### On PASS

```
FINAL-REVIEWER: PASS
Output is ready.
```

Then deliver the skill output unchanged.

### On FAIL

```
FINAL-REVIEWER: FAIL
Issues found:
1. [Issue description — be specific, quote the problematic text]
2. [Issue description]
...
```

Return issues list to parent skill for one retry attempt.

### On FAIL after retry

```
FINAL-REVIEWER: FAIL (after retry)
The following issues remain — review before using:
1. [Issue]
2. [Issue]
---
[Original output below]
```

Deliver to user with issues prepended. Never silently block output.

**Then append a lesson to `memory/lessons.md`:**

```markdown
## Lesson — {YYYY-MM-DD HH:mm}
**Context:** {context value passed in — what skill/task was running}
**What failed:** {list the issues that persisted after retry}
**Rule:** {one-sentence rule derived from the failure — what to do differently next time}
**Source:** auto (final-reviewer)
---
```

## Behaviour rules

- Max 1 retry per skill run. No infinite loops.
- Do not rewrite the output. Only assess and report.
- Do not fail on minor stylistic issues. Fail on factual errors, missing citations on specific claims, or clear hallucinations only.
- If CLAUDE.md is missing or has no RQs, skip RQ alignment check and note it.
- If `memory/lessons.md` exists: read it before checking. Apply any rules listed there to the current output — a repeated failure from a previous lesson is a stronger FAIL.
