---
name: find-gap
description: Find my research gap, write my research contribution, what gap does my research fill, identify the research gap, write introduction gap section.
---

# find-gap workflow

## Steps
1. Call `literature-review` skill (gap mode).
   - Dispatches lit-reviewer agent in gap mode.
   - Produces gap analysis → `output/temp/litreview-gap-*.md`.
2. Call `thesis-writing` skill to draft intro/contribution section using the gap analysis.
   - Saves → `output/temp/thesis-introduction-*.md` (or contribution sub-section).
3. Deliver outputs. Remind user: "Promote approved files to output/final/."

## Pause on failure
If gap mode FAIL: surface issues. Do not proceed to thesis-writing.
