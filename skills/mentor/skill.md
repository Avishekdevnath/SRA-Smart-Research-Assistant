---
name: mentor
description: Ask mentor, what should I focus on, am I on track, strategic advice, what should I work on next, mentor check-in, research guidance, where am I in my research.
---

# mentor

Reads workspace state and dispatches mentor agent to provide honest strategic guidance.

## When to use

Trigger: "ask mentor", "what should I focus on", "am I on track", "strategic advice", "mentor check-in", "where am I in my research".

## Steps

1. Read `CLAUDE.md`: topic, RQs, supervisor, target submission date, current focus.
2. Glob `notes/*.md` → count notes, extract tags and dates.
3. Glob `drafts/*.md` + `output/temp/thesis-*.md` → list existing drafts and dates.
4. Read `supervisor/` → find most recent log entries, list open action items.
5. Check `output/temp/` for recent quality check outputs (argmap, methodcheck, peerreview, factcheck).
6. Get optional question from user if they included one.
7. Build `workspace_summary` from above.
8. Dispatch mentor agent with: `workspace_summary`, `question`, `rqs`.
9. Receive guidance. Deliver directly (interactive — no file saved).

## Notes

- Does not save to file — guidance is conversational.
- Does not execute tasks — advises only. User decides what to do.
- Can be run at any time, not just before supervisor meetings.
