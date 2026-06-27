---
name: research-workspace
description: Set up research workspace, initialize research project, create project structure, first-time setup. Run once per project.
---

# research-workspace

One-time setup skill. Scaffolds the full folder structure, names your assistant, and creates a `CLAUDE.md` for a new research project.

## When to use

Trigger: "set up research workspace", "initialize research project", "start new project", first run in a new project directory.

Run once per project. If folders already exist, skip creation but offer to update CLAUDE.md.

## Steps

### Step 0 — Name your assistant

Ask: "What would you like to call your research assistant? (e.g. Aria, Nova, Rex — or press Enter to skip)"

- Store answer as `{assistant_name}`. If skipped, use `SRA`.
- This name will be stored in `CLAUDE.md` and used in all responses.

### Step 1 — Create folder structure

Create in the current working directory:

```
papers/
notes/
drafts/
data/
logs/
memory/
reference/
reference/figures/
reference/templates/
output/
output/temp/
output/final/
archive/
```

### Step 2 — Create `memory/lessons.md`

```markdown
# Lessons Learned

This file is maintained automatically. Entries are appended when:
- final-reviewer finds a persistent failure
- User explicitly teaches the assistant ("note mistake", "remember this")

Do not edit manually unless correcting an error.

---
```

### Step 3 — Create `CLAUDE.md`

Use template below. Ask user to fill in their details, or create with placeholders and remind them.

### Step 4 — Confirm

List all folders created. Say: "{assistant_name} is ready. Add your first papers to `papers/`, then say `ingest this paper` or `find and ingest papers on {topic}`."

## CLAUDE.md Template

```markdown
# Research Project

## Assistant
assistant_name: {assistant_name}
lessons_file: memory/lessons.md

## Topic
[Your research topic — one paragraph]

## Research Questions
1. RQ1: [First research question]
2. RQ2: [Second research question]
3. RQ3: [Third research question — add/remove as needed]

## Supervisor / Advisor
- Name: [Supervisor name]
- Institution: [Institution]
- Meeting schedule: [e.g., fortnightly]

## Writing Style
- Format: [LaTeX / Markdown]
- Citation style: [APA / Harvard / IEEE / Vancouver]
- Target venue: [Conference / Journal / Thesis]
- Voice: [e.g., formal academic, third person]
- Template file: [e.g., reference/templates/ieee.cls]

## Folder Rules
- Generated files → output/temp/ (review, then promote to output/final/)
- Figures → reference/figures/ (stable paths for \includegraphics)
- Stale drafts → archive/ (never delete)
- Output naming: output/temp/{skill}-{slug}-{YYYYMMDDHHmm}.md

## Status
- Started: [YYYY-MM-DD]
- Target submission: [YYYY-MM-DD]
- Current focus: [e.g., literature review]
```
