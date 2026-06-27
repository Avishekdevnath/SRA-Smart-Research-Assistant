---
name: fact-check
description: Fact-check this, verify claims, check citations, verify this draft, check references are accurate, confirm sources support claims, before submission check.
---

# fact-check

Extracts all factual claims from a draft and verifies them — both citation integrity (does the source say this?) and web verification (is it independently confirmable?).

## When to use

Trigger: "fact-check this", "verify claims in [section]", "check my citations are accurate", called by `pre-supervisor` and `submission-prep` workflows.

## Steps

1. Read the draft (file path or pasted text).
2. Read `reference/refs.bib` to load available citation keys.

3. Extract all factual claims: sentences containing statistics, named results, dates, attributed findings, quotes. Pair each with its `\cite{key}` if present.

   Claim types to extract:
   - Statistics: "X% of ...", "N studies found ..."
   - Named results: "Smith (2023) showed that ..."
   - Attributed findings: "... has been shown to \cite{key}"
   - Direct quotes: text in quotation marks with citation

4. For each citation key, look up the matching note in `notes/` (match on `Citation key:` field). Extract the `source_quote` from `Quotes` section if available.

5. Group claims into batches of 5. Dispatch one fact-checker agent per batch in parallel.

6. Collect all results. Build report:

```
# Fact-Check Report
Draft: {filename}
Date: {YYYY-MM-DD}
Claims checked: {N}

## Results

### VERIFIED ({N})
- "{claim}" (\cite{key}) — confirmed by {source}

### DISPUTED ({N})
- "{claim}" (\cite{key})
  Issue: {specific problem}
  Action: {what to fix}

### UNVERIFIABLE ({N})
- "{claim}" (\cite{key})
  Reason: {why unverifiable}
  Action: find a primary source or soften the claim

### Uncited claims ({N})
- "{claim}" — no citation present
  Action: add \cite{} or rephrase as opinion/inference
```

7. Save report → `output/temp/factcheck-{draft-slug}-{YYYYMMDDHHmm}.md`
8. Pass report through final-reviewer.
9. Deliver report. Do NOT edit the draft — report only.

## Constraints

- fact-check = web to *confirm* existing claims only.
- Do not add new sources to refs.bib during fact-check — that is citation-manager's job.
- Do not rewrite draft — report only.
