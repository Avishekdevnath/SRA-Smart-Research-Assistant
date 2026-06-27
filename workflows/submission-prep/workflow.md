---
name: submission-prep
description: Prepare for submission, final checks, ready to submit, pre-submission review, submission checklist.
---

# submission-prep workflow

Full submission readiness check. More thorough than pre-supervisor.

## Steps
1. Ask user: which sections/chapters to check?
2. Call `argument-map` skill on all sections (parallel).
   - Saves maps → `output/temp/argmap-{section}-*.md`.
3. Call `methodology-check` skill.
   - Saves report → `output/temp/methodcheck-*.md`.
4. Call `fact-check` skill on all sections.
   - Saves report → `output/temp/factcheck-*.md`.
5. Call `academic-proofread` skill on all sections.
   - Saves proofread versions → `output/temp/proofread-{section}-*.md`.
6. Call `peer-review` skill on all sections (sequential — peer-reviewer runs as single instance per section).
   - Saves reviews → `output/temp/peerreview-{section}-*.md`.
7. Deliver submission readiness summary:
   - Outstanding MAJOR argument weaknesses
   - Methodology validity threats (WEAK dimensions)
   - Disputed/unverifiable claims requiring action
   - Language issues from proofread (types and counts)
   - Peer review recommendations (REJECT / MAJOR REVISION = must fix before submit)
   - Checklist: [ ] Argument ✓ [ ] Methodology ✓ [ ] Facts ✓ [ ] Proofread ✓ [ ] Peer review ✓

## Pause on failure
If any step FAIL: surface issues. Do not mark that checklist item complete.

## Note
Order: argument → methodology → fact-check → proofread → peer-review.
Reason: structural and validity issues (steps 1–3) may require rewrites that invalidate proofreading (step 4), so proofread runs after structural checks are resolved.
