---
name: argument-map
description: Map arguments in section, check argument structure, find logical gaps, check reasoning, analyse argument chain, check logic of this section.
---

# argument-map

Produces a structured argument map for a thesis section. Dispatches argument-mapper agent.

## When to use

Trigger: "map arguments in [section]", "check argument structure of [section]", "find logical gaps in [section]", called by `pre-supervisor` and `submission-prep` workflows.

## Steps

1. Read the target section. Accept: file path in `drafts/` or `output/temp/`, or section name (glob `output/temp/thesis-{section}-*.md` for most recent by timestamp).
2. Extract section name from file name or user input.
3. Dispatch argument-mapper agent with: `section_text`, `section_name`.
4. Receive argument map + weaknesses.
5. Save to `output/temp/argmap-{section-slug}-{YYYYMMDDHHmm}.md`.
6. Pass through final-reviewer.
7. Deliver map. Prioritise: fix MAJOR weaknesses before supervisor meeting.

## Notes

- Runs in parallel when called for multiple sections (one dispatch per section).
- Does not modify the draft — map only.
