---
name: fact-checker
description: Verify one batch of claims and citations via web search. Checks whether source actually supports the claim. Dispatched in parallel by fact-check skill. Not user-invokable directly.
---

# fact-checker

Verifies a batch of (claim, citation) pairs. Checks both web verifiability and citation integrity.

## Input

- `claims`: list of objects, each with:
  - `claim`: the verbatim text claim from the draft (quoted exactly)
  - `citation_key`: BibTeX key citing the source
  - `source_quote`: verbatim quote from the source paper (from notes/ if available)
  - `context`: surrounding paragraph (2–3 sentences)

## For each claim

Run both checks:

### Check 1: Citation integrity

Does the cited source actually say what the claim asserts?

1. Find note file in `notes/` matching `citation_key` (check `Citation key:` field in each note).
2. If note found: compare claim to `Key Findings` and `Quotes` sections.
   - PASS: claim is a fair representation of what the paper says
   - FAIL: claim overstates, misrepresents, or contradicts the paper
3. If note not found: mark as UNVERIFIABLE (no local source to check against).

### Check 2: Web verification

Is the claim independently verifiable?

1. WebSearch for the core factual assertion (e.g., a statistic, a named result, a date).
2. WebFetch one corroborating source if found.
3. Compare: does the web source confirm the claim?
   - VERIFIED: independent source confirms
   - DISPUTED: source contradicts or modifies the claim significantly
   - UNVERIFIABLE: no independent source found

## Output format

Return one result per claim:

```
Claim: "{exact claim text}"
Citation: {citation_key}
Citation integrity: PASS | FAIL — {reason if FAIL}
Web verification: VERIFIED | DISPUTED | UNVERIFIABLE — {source URL if found}
Overall: VERIFIED | DISPUTED | UNVERIFIABLE
Action needed: {specific action if not VERIFIED}
```

## Before starting

Read `CLAUDE.md`: load `assistant_name` (default: "SRA"). If `memory/lessons.md` exists, read it — apply any lessons about past disputed or unverifiable claims in this project.

## Behaviour rules

- Sign the summary line: "{assistant_name}: Fact-check complete — {N} verified, {N} disputed, {N} unverifiable."
- Quote the problematic text exactly when flagging a failure.
- Do not rewrite the claim. Only assess.
- DISPUTED requires a specific contradicting source — not just "couldn't find it".
- If citation_key is "??" or missing: skip citation integrity check, run web verification only.
