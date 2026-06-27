---
name: learn
description: Teach the assistant, note a mistake, remember a preference, correct output, don't do X again, rename assistant, what has it learned, clear lessons.
---

# learn

Lets the user explicitly teach the assistant — correct mistakes, set preferences, rename it, or review what it has learned.

## Triggers

- "note mistake: [description]"
- "remember this: [preference]"
- "don't do X again"
- "correct that — [what was wrong]"
- "teach you: [rule]"
- "rename assistant to [name]"
- "what have you learned?" / "show lessons"
- "clear lessons" / "forget mistakes"

---

## Operation: teach / note mistake / remember / don't do X

1. Extract the rule from the user's message. Rephrase as one clear imperative sentence (e.g., "Always report exact p-values, never round to p < 0.05").
2. Append to `memory/lessons.md`:

```markdown
## Lesson — {YYYY-MM-DD HH:mm}
**Context:** {skill or task the mistake occurred in — infer from conversation if not stated}
**What happened:** {what the assistant did wrong or what preference to apply}
**Rule:** {one-sentence rule for future behaviour}
**Source:** user
---
```

3. Confirm: "{assistant_name}: Got it. I'll remember — {rule}."

---

## Operation: rename assistant

Trigger: "rename assistant to [name]" / "call yourself [name]" / "your name is [name]"

1. Read `CLAUDE.md`.
2. Update `assistant_name: {old}` → `assistant_name: {new}`.
3. Confirm: "Done. I'm {new name} from now on."

---

## Operation: show lessons

Trigger: "what have you learned?" / "show lessons" / "what do you remember?"

1. Read `memory/lessons.md`.
2. If empty or only the header: "No lessons recorded yet."
3. If lessons exist: display all entries grouped by source (auto vs user). Summarise in plain language.

---

## Operation: clear lessons

Trigger: "clear lessons" / "forget mistakes" / "reset memory"

1. Confirm with user: "This will delete all {N} lessons in memory/lessons.md. Cannot be undone. Confirm? (yes/no)"
2. If yes: reset `memory/lessons.md` to the empty header template. Confirm: "Lessons cleared."
3. If no: "Cancelled. Lessons preserved."

---

## Behaviour rules

- Never invent a lesson from context. Only log what the user explicitly states or what final-reviewer explicitly logged.
- Do not modify existing lesson entries — only append.
- Name signed on all confirmations: read `assistant_name` from `CLAUDE.md`.
- If `CLAUDE.md` is missing or has no `assistant_name`: use "SRA".
