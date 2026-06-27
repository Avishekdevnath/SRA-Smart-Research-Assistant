---
name: peer-review
description: Peer review this section, simulate examiner review, what would a reviewer say, review this chapter as a journal reviewer, examiner feedback, cold read of this section.
---

# peer-review

Simulates an external examiner or journal reviewer reading a section cold. Dispatches peer-reviewer agent.

## When to use

Trigger: "peer review [section]", "simulate examiner review", "what would a reviewer say about this", "review this as a journal reviewer", called by `pre-supervisor` and `submission-prep` workflows.

## Steps

1. Read target section or chapter. Accept: file path or section name (glob most recent from `output/temp/thesis-{section}-*.md` by timestamp).
2. Ask user: target venue — thesis / journal / conference? (Default: thesis)
3. Read `CLAUDE.md` for RQs.
4. Generate section slug (e.g., "discussion", "chapter2-litreview").
5. Dispatch peer-reviewer agent with: `section_text`, `section_name`, `target_venue`, `rqs`.
6. Receive structured review.
7. Save to `output/temp/peerreview-{section-slug}-{YYYYMMDDHHmm}.md`.
8. Pass through final-reviewer.
9. Deliver. Highlight: recommendation and major concerns.
