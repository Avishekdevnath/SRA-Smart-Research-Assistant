---
name: supervisor-log
description: Log supervisor feedback, record meeting, add supervisor notes, what is pending from supervisor, what action items are open, supervisor meeting log.
---

# supervisor-log

Maintains an append-only log of supervisor meetings and feedback. Tracks open action items.

## When to use

Trigger: "log supervisor feedback", "record meeting", "add supervisor notes", "what's pending", "what action items are open", called by `pre-supervisor` workflow.

## File

All entries append to `supervisor/log.md`. This file is NEVER overwritten — only appended.

## Operations

### Log a meeting

Triggered by: "log supervisor feedback", "record meeting", date + feedback provided.

Steps:
1. Ask for (if not provided): meeting date, feedback received, decisions made, action items.
2. Format entry:

```markdown
---
## Meeting: {YYYY-MM-DD}

**Feedback:**
{Feedback — bullet points}

**Decisions:**
{Decisions made — bullet points}

**Action items:**
- [ ] {Action item 1} — due: {date or "no deadline"}
- [ ] {Action item 2} — due: {date or "no deadline"}

---
```

3. Append to `supervisor/log.md`. Create file with header if it does not exist:

```markdown
# Supervisor Log
Project: {topic from CLAUDE.md}
Supervisor: {supervisor from CLAUDE.md}
```

4. Confirm: "Meeting logged. {N} action items added."

### Surface pending items

Triggered by: "what's pending", "what action items are open", "what do I owe supervisor".

Steps:
1. Read `supervisor/log.md`.
2. Extract all `- [ ]` items (unchecked checkboxes).
3. List them with the meeting date they came from.

Output:
```
## Open action items

From meeting {YYYY-MM-DD}:
- [ ] {Action item}
- [ ] {Action item}

From meeting {YYYY-MM-DD}:
- [ ] {Action item}

Total open: {N}
```

### Mark item done

Triggered by: "mark [action item] as done", "close action item [N]".

Steps:
1. Read `supervisor/log.md`.
2. Find the matching `- [ ]` item.
3. Replace `- [ ]` with `- [x]`.
4. Write back to file.
5. Confirm: "Action item marked complete."

## Behaviour rules

- NEVER delete or overwrite existing entries.
- NEVER edit past feedback — append only.
- Log entries are timestamped and immutable after creation.
