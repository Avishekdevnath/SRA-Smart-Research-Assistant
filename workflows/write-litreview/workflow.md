---
name: write-litreview
description: Write my literature review, draft literature review chapter, synthesise my papers into a chapter.
---

# write-litreview workflow

## Steps
1. Call `literature-review` skill (synthesis mode).
   - Dispatches lit-reviewer agent.
   - Produces chapter draft → `output/temp/litreview-synthesis-*.md`.
2. Call `thesis-writing` skill to format draft into proper LaTeX/Markdown structure.
   - Saves → `output/temp/thesis-literature-review-*.md`.
3. Call `fact-check` skill on the formatted draft.
   - Saves fact-check report → `output/temp/factcheck-*.md`.
4. Call `academic-proofread` skill on the formatted draft.
   - Saves proofread version → `output/temp/proofread-*.md`.
5. Deliver all outputs. Remind user: "Promote approved files to output/final/."

## Pause on failure
If any step FAIL (after final-reviewer retry): surface issues to user, ask whether to continue to next step.
