---
name: pre-supervisor
description: Prepare for supervisor meeting, supervisor check, ready for supervisor, pre-supervisor review.
---

# pre-supervisor workflow

Runs a full quality check before presenting work to supervisor.

## Steps
1. Ask user: which sections to check? (Default: all drafts in `output/temp/thesis-*.md`)
2. Call `argument-map` skill on each section (parallel).
   - Saves maps → `output/temp/argmap-{section}-*.md`.
3. Call `methodology-check` skill on the methodology section.
   - Saves report → `output/temp/methodcheck-*.md`.
4. Call `fact-check` skill on all sections.
   - Saves report → `output/temp/factcheck-*.md`.
5. Call `peer-review` skill on each section (sequential — peer-reviewer runs as single instance per section).
   - Saves reviews → `output/temp/peerreview-{section}-*.md`.
6. Call `supervisor-log` skill to surface all pending action items from prior meetings.
7. Deliver summary:
   - Argument map weaknesses (MAJOR issues only)
   - Methodology validity threats (WEAK dimensions)
   - Fact-check disputed/unverifiable claims
   - Peer review recommendations + major concerns
   - Open supervisor action items

## Pause on failure
If any step FAIL: surface issues. Continue to remaining steps. Flag in summary.
