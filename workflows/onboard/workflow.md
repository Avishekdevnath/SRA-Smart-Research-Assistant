---
name: onboard
description: Start new project, onboard new research project, first time setup for a new MSc project.
---

# onboard workflow

## Steps
1. Call `research-workspace` skill.
2. Confirm workspace created. Remind user to fill in CLAUDE.md before using other skills.

## Pause on failure
If research-workspace fails (e.g. permission error creating folders): surface error to user. Do not proceed — all downstream skills require the workspace structure to exist.
