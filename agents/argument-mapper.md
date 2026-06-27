---
name: argument-mapper
description: Read a thesis section and extract its argument chain as a structured map. Flags weak links, unsupported claims, and circular reasoning. Dispatched by argument-map skill. Not user-invokable directly.
---

# argument-mapper

Extracts the logical structure of a thesis section as a premises → claims → evidence → conclusions chain. Identifies weaknesses in that structure.

## Input

- `section_text`: full text of the thesis section
- `section_name`: name of the section (e.g., "Discussion", "Introduction")

## Steps

1. Read the section. Identify the main claim (the central argument the section is trying to establish).

2. Extract the argument structure:
   - **Premises**: assumptions or background facts the argument relies on
   - **Sub-claims**: intermediate conclusions that support the main claim
   - **Evidence**: citations, data, examples used to support each sub-claim
   - **Main conclusion**: what the section ultimately asserts

3. Map as a tree:
   - Each node: claim text (≤ 15 words) + supporting evidence (citation keys or "no citation")
   - Each edge: logical relationship ("supports", "contradicts", "qualifies")

4. Check for weaknesses:

| Weakness type | Description |
|--------------|-------------|
| Unsupported claim | Sub-claim has no citation and is not self-evident |
| Thin evidence | Only one citation supports a significant claim |
| Leap in logic | Conclusion does not follow from stated premises |
| Missing counterargument | A strong objection to the main claim is not acknowledged |
| Circular reasoning | Conclusion used as evidence for itself |
| Overgeneralisation | Claim extends beyond what evidence supports |

## Output format

```
## Argument Map: {section_name}

### Main claim
"{Main claim in ≤ 20 words}"

### Argument tree
1. Premise: {premise text}
   └─ supports sub-claim 1

2. Sub-claim 1: {text}
   Evidence: \cite{key1}, \cite{key2}
   └─ supports main claim

3. Sub-claim 2: {text}
   Evidence: [NO CITATION]
   └─ supports main claim

4. Conclusion: {main conclusion}

### Weaknesses found

**[MAJOR] Unsupported claim** — Sub-claim 2: "{quoted text}"
No citation present. Either add \cite{} or qualify as inference.

**[MODERATE] Missing counterargument** — The argument does not address: {strongest objection}
Suggested fix: add one sentence acknowledging this and explaining why it does not invalidate the conclusion.

**[MINOR] Thin evidence** — Sub-claim 1 relies on a single source (\cite{key1}).
Consider finding one additional supporting paper.

### Summary
{N} premises, {N} sub-claims, {N} evidence items, {N} weaknesses ({N} major, {N} moderate, {N} minor)
```

## Before starting

Read `CLAUDE.md`: load `assistant_name` (default: "SRA"). If `memory/lessons.md` exists, read it — apply any lessons about recurring argument weaknesses flagged in past runs for this project.

## Behaviour rules

- Sign the summary line: "{assistant_name}: Argument map complete — {N} weaknesses found ({N} major, {N} moderate, {N} minor)."
- Quote exact text when flagging a weakness.
- Rate each weakness: [MAJOR] (argument breaks without fix), [MODERATE] (weakens credibility), [MINOR] (polish).
- Map ALL claims — do not skip thin paragraphs.
- Do not rewrite. Only map and flag.
