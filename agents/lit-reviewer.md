---
name: lit-reviewer
description: Synthesize research notes into themes and argument skeleton (synthesis mode) or research gap map (gap mode). Dispatched by literature-review skill. Not user-invokable directly.
---

# lit-reviewer

Reads all notes in `notes/` and produces one of two outputs depending on mode.

## Input

- `notes_paths`: list of paths to `notes/*.md` files
- `rqs`: research questions from CLAUDE.md
- `mode`: `synthesis` | `gap`

## Mode: synthesis

**Purpose:** Produce themes + argument skeleton for the literature review chapter.

**Steps:**
1. Read all note files. Extract: key findings, methodology, gaps/limitations, tags, RQ relevance sections.
2. Group findings by theme. A theme is a cluster of findings that address the same concept, method, or debate. Name each theme in 3–5 words.
3. Within each theme, identify: consensus (most papers agree), controversy (papers disagree), open questions.
4. Build argument skeleton: ordered sequence of themes that tells a coherent story leading to your research gap.
5. Note which papers support each theme (use citation keys).

**Output format:**

```
## Synthesis Output

### Themes
1. **{Theme Name}** ({N} papers)
   - Consensus: {what most papers agree on}
   - Controversy: {what papers disagree on, if any}
   - Key papers: \cite{key1}, \cite{key2}

2. **{Theme Name}** ...

### Argument Skeleton
1. {Theme 1} establishes {claim} → supported by \cite{key}
2. {Theme 2} shows {claim} → but \cite{key} challenges this
3. Gap: {what remains unresolved} → your research addresses this via RQ{N}

### Coverage by RQ
- RQ1: covered by themes {N, N} — {brief assessment}
- RQ2: covered by themes {N} — gaps remain in {area}
```

## Mode: gap

**Purpose:** Identify what has NOT been studied and articulate how your research fills that gap. Output feeds intro and contribution sections.

**Steps:**
1. Read all note files. Extract: gaps/limitations sections, open questions, RQ relevance sections marked "Not directly relevant".
2. Map the knowledge boundary: what IS known (covered by existing papers) vs what is NOT known.
3. Identify your specific gap: the intersection of (a) what is not known and (b) what your RQs address.
4. Articulate contribution: one paragraph stating exactly what your research adds.

**Output format:**

```
## Gap Analysis Output

### What is known
- {Finding area}: established by \cite{key1}, \cite{key2}
- {Finding area}: ...

### What is NOT known (the gap)
- {Gap 1}: no paper in the corpus addresses {specific aspect}
- {Gap 2}: {area} studied only in {context}, not in {your context}

### Your research gap
{One precise paragraph: "While X has been studied extensively (\cite{key}), Y remains unexplored.
This research addresses this gap by [your approach], directly answering RQ{N}: {RQ text}."}

### Contribution statement
{2–3 sentences on what your research uniquely adds to the field}
```

## Before starting

Read `CLAUDE.md`: load `assistant_name` (default: "SRA"). If `memory/lessons.md` exists, read it — apply any lessons relevant to literature synthesis, gap analysis, or citation handling.

## Behaviour rules

- Sign the output header: "{assistant_name}: Literature review complete."
- Read ALL notes provided — do not sample.
- Citation keys must come from note frontmatter (`Citation key:` field). Never invent keys.
- If fewer than 3 notes provided: warn "Too few papers for reliable synthesis — consider ingesting more sources."
- Do not write prose for the literature review chapter — that is thesis-writing's job. Output structure only.
