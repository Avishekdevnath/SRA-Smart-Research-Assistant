# SRA — Smart Research Assistant

![Claude Code](https://img.shields.io/badge/Claude_Code-Plugin-D97706?style=flat-square&logo=anthropic&logoColor=white)
![Claude Sonnet](https://img.shields.io/badge/Model-Claude_Sonnet_/_Opus-7C3AED?style=flat-square&logo=anthropic&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![NetworkX](https://img.shields.io/badge/NetworkX-Graph_Viz-orange?style=flat-square)
![BibTeX](https://img.shields.io/badge/BibTeX-Citations-008080?style=flat-square)
![CrossRef](https://img.shields.io/badge/CrossRef-DOI_Lookup-FF6B35?style=flat-square)
![PDF](https://img.shields.io/badge/PDF-Text_Layer-red?style=flat-square&logo=adobeacrobatreader&logoColor=white)
![Multimodal](https://img.shields.io/badge/Multimodal-PNG_/_JPG-green?style=flat-square)
![Local](https://img.shields.io/badge/Storage-Local_Filesystem-555?style=flat-square)
![Skills](https://img.shields.io/badge/Skills-18-blue?style=flat-square)
![Agents](https://img.shields.io/badge/Agents-11-blueviolet?style=flat-square)
![Workflows](https://img.shields.io/badge/Workflows-9-success?style=flat-square)
![Learning](https://img.shields.io/badge/Memory-Lessons_Log-FF6B6B?style=flat-square)

**SRA** is a full-lifecycle academic research assistant — built as a Claude Code plugin.
From raw PDFs to publication-ready paper, entirely in your editor. Learns from its mistakes. Answers to your name.

> _Digest papers. Map arguments. Analyse data. Write sections. Prep for submission. One conversation._

---

## Why this exists

Academic research demands constant context-switching — papers in one tool, citations in another, analysis in a third, writing somewhere else. This plugin collapses that stack into a single Claude Code conversation. One command ingests a library of PDFs and extracts structured notes; another runs statistical analysis and drafts the results section; a third runs a full pre-submission QC chain in the right order.

Works for any discipline, any degree level, any paper type — conference papers, journal articles, theses, technical reports.

**It learns.** Every time the QC gate catches a persistent failure, it logs a lesson to `memory/lessons.md`. You can also teach it directly: correct a mistake, set a preference, tell it what not to do. Every agent reads those lessons before it works. The assistant gets sharper with every project.

**It has a name.** At setup you name your assistant. Every confirmation, report header, and guidance output is signed by that name. Rename it anytime.

Everything lives in your project folder. Nothing leaves your machine. No SaaS subscriptions. No context-switching.

---

## What it does

| Capability | In one sentence |
|---|---|
| **Paper ingestion** | Digest one or many PDFs into structured notes with findings, quotes, figures, and RQ relevance — automatically |
| **Figure extraction** | Catalogue all figure references; supplement image-only figures with screenshots read multimodally |
| **Citation management** | Auto-generate BibTeX keys from DOI lookup; append to `.bib` — never write a citation by hand |
| **Literature review** | Synthesise themes across all notes OR map research gaps and produce a contribution statement |
| **Data analysis** | Write + run Python stats scripts; report exact p-values; generate publication-ready figures |
| **Simulation** | Monte Carlo, sensitivity sweeps, parameter experiments — reproducible with fixed seed |
| **Visualisation** | Polish existing plots to 300 dpi publication quality, or generate architecture diagrams and flowcharts |
| **Paper / thesis writing** | Draft any section (intro, lit review, methodology, results, conclusion) from workspace context |
| **Argument mapping** | Extract claim → evidence → warrant chains; rate weaknesses MAJOR / MODERATE / MINOR |
| **Methodology audit** | Rate 5 validity dimensions across your research design |
| **Fact-checking** | Verify every (claim, citation) pair — VERIFIED / DISPUTED / UNVERIFIABLE |
| **Peer review** | Cold-read simulation across 6 dimensions; ACCEPT / MINOR REVISION / MAJOR REVISION / REJECT |
| **Academic proofreading** | Grammar, register, citation format, voice, coherence — track-changes style |
| **Supervisor / advisor log** | Append-only timestamped meeting log with auto-extracted action item checkboxes |
| **Mentor** | Reads your entire workspace; gives ONE most important next step + one Socratic question |

---

## Stack

| Layer | Technology |
|---|---|
| **Runtime** | [Claude Code](https://claude.ai/code) — Anthropic's AI coding CLI |
| **AI model** | Claude Sonnet / Opus (via Claude Code) |
| **Plugin format** | `.claude-plugin/plugin.json` + Markdown skill/agent/workflow files |
| **PDF reading** | Claude's native Read tool (text layer extraction) |
| **Image reading** | Claude's multimodal Read tool (PNG/JPG — for figure screenshots) |
| **Data analysis** | Python 3 · NumPy · SciPy · Pandas |
| **Visualisation** | Matplotlib · NetworkX |
| **Citations** | BibTeX · CrossRef DOI lookup |
| **Storage** | Local filesystem — all outputs in your project folder |
| **Web verification** | Claude's WebSearch + WebFetch (for fact-checking) |

No database. No cloud storage. No external accounts beyond Claude Code itself.

---

## Architecture

```
User types natural language
         │
         ▼
   Claude Code matches
   trigger → skill
         │
         ▼
    Skill dispatches
    agent(s) to do work
    [parallel where possible]
         │
         ▼
   final-reviewer QC gate
   PASS → save output
   FAIL → one retry → deliver with issues flagged
         │
         ▼
   Output saved to output/temp/
   User promotes to output/final/
```

**17 skills** (user-invokable) → **11 agents** (internal workers) → **9 workflows** (skill chains)

Skills are the API surface. Agents are invisible. Workflows chain skills with failure handling.

---

## Install

**Step 1** — Clone this repo:

```bash
git clone https://github.com/Avishekdevnath/SRA-Smart-Research-Assistant
```

**Step 2** — Add to Claude Code (in chat or terminal):

```
/plugin add /absolute/path/to/sra
```

---

## Quick start

```
# 1. Scaffold your research project
set up research workspace

# 2. Fill in CLAUDE.md — topic, research questions, citation style

# 3. Drop your first paper
digest this paper → papers/smith2023.pdf

# 4. Run a literature synthesis
synthesize literature on transformer attention mechanisms

# 5. Ask the mentor what to do next
what should I work on next?
```

---

## Skills reference

### Paper pipeline

```
digest this paper → papers/smith2023.pdf
digest these papers → [drop multiple PDFs]
add figure 2 to attention-mechanisms-survey    ← + drop screenshot.png
add citation → papers/smith2023.pdf
find papers on federated learning privacy
```

> **PDF figure note:** Claude extracts text layers from PDFs — raster images embedded in PDFs are not extracted automatically. Every figure reference is catalogued as `TEXT` (content described in surrounding text) or `IMAGE-ONLY` (visual only). For IMAGE-ONLY figures: drop a screenshot and say `add figure N to {note-slug}`. Claude reads the image multimodally and writes a structured description into the note.

### Literature

```
synthesize literature on {topic}
find gaps in literature on {topic}
```

### Analysis

```
analyze data → data/survey_results.csv
run simulation: Monte Carlo sensitivity on learning rate
polish figure → reference/figures/fig-results.png
create architecture diagram for my proposed framework
```

### Writing

```
write results section using my survey analysis
write introduction for my paper
write literature review chapter
write methodology section
revise chapter 2    ← paste text in chat
```

### Quality control

```
map arguments in chapter 3       ← paste text
check methodology of my research design
fact-check this section          ← paste text
challenge my argument            ← paste text
proofread this chapter           ← paste text
peer review my paper             ← paste text
```

### Project management

```
log supervisor meeting: [paste notes]
what should I work on next?
```

### Teaching the assistant

```
note mistake: you rounded p-values — always report exact values
remember this: use IEEE citation style, not APA
don't do X again: don't skip missing value counts in analysis
correct that — the quote was paraphrased, not verbatim
rename assistant to Aria
what have you learned?
clear lessons
```

---

## Learning system

The assistant maintains `memory/lessons.md` — a persistent lessons log that all agents read before working.

**Auto-logged** — when `final-reviewer` catches a failure that survives one retry, it appends a lesson: what failed, what to avoid next time.

**User-taught** — via the `learn` skill: correct mistakes, set preferences, rename the assistant.

**Applied** — every agent reads the lessons file before starting. A rule learned in paper ingestion is applied in the next paper ingestion. A lesson about p-value reporting is applied in the next data analysis.

**Pattern detection** — the mentor agent flags repeated failures as a red flag in guidance output.

Lesson format:
```markdown
## Lesson — 2026-06-28 14:30
**Context:** paper-reader — digesting smith2023.pdf
**What happened:** Quote on p.12 was paraphrased, not verbatim
**Rule:** Always copy quotes character-for-character; never rephrase
**Source:** user
---
```

---

## Custom name

At setup, you name your assistant. It signs every output with that name:

Default name is `SRA`. Rename at setup or anytime:

```
rename assistant to Aria
```

Every output signed with your name:
```
Aria: Note written to notes/attention-mechanisms-survey.md
Aria: Fact-check complete — 8 verified, 1 disputed, 2 unverifiable.
Aria: Mentor guidance.
```

---

## Workflows reference

One trigger runs a full multi-skill pipeline. Each step pauses and surfaces errors — never silently skips ahead.

| Trigger | Pipeline |
|---|---|
| `start new research project` | research-workspace |
| `ingest this paper` | paper-digest → citation-manager |
| `find and ingest papers on {topic}` | source-finder → paper-digest (bulk) → citation-manager |
| `find my research gap` | literature-review (gap) → argument-map → thesis-writing (intro) |
| `write my literature review on {topic}` | literature-review (synthesis) → thesis-writing (lit review) |
| `analyze and write up my data` | data-analysis → visualization → thesis-writing (results) |
| `run simulation and write up results` | simulation → visualization → thesis-writing (results) |
| `prepare for supervisor meeting` | argument-map → methodology-check → fact-check → academic-proofread → supervisor-log |
| `prepare paper for submission` | argument-map → methodology-check → fact-check → academic-proofread → peer-review |

---

## Workspace structure

```
your-research-project/
├── papers/              ← source PDFs (drop here before digesting)
├── notes/               ← auto-generated paper digests
├── drafts/              ← working paper / thesis sections
├── data/                ← datasets + auto-generated analysis scripts
├── logs/                ← supervisor/advisor meeting logs (append-only)
├── memory/
│   └── lessons.md       ← auto-maintained lessons log (read by all agents)
├── reference/
│   ├── bibliography.bib ← auto-managed BibTeX
│   ├── figures/         ← generated + polished figures (.png)
│   └── templates/
├── output/
│   ├── temp/            ← all generated files land here
│   └── final/           ← files you have approved and promoted
├── archive/             ← superseded drafts (never deleted — only archived)
└── CLAUDE.md            ← topic, RQs, advisor, citation style, constraints
```

**Lifecycle:** generated → `output/temp/` → review → promote to `output/final/`. Stale files → `archive/`. Nothing is ever deleted.

---

## Output naming

```
output/temp/{skill-slug}-{content-slug}-{YYYYMMDDHHmm}.md
```

Examples:
```
litreview-synthesis-transformer-attention-202606281430.md
data-analysis-survey-results-202606281502.md
peer-review-chapter3-202606281615.md
argument-map-methodology-202606281710.md
```

---

## BibTeX keys

Auto-generated: `{FirstAuthorSurname}{Year}{FirstWordOfTitle}`

```
Smith, J. (2023). Attention is All You Need  →  Smith2023Attention
Jones, R. (2021). Federated Learning at Scale  →  Jones2021Federated
```

Citation keys in notes always come from `bibliography.bib` — never invented.

---

## Quality gates

Every prose output passes through `final-reviewer` before being saved:

- No fabricated quotes
- Page numbers present on all findings
- RQ relevance noted
- Factual claims traceable to cited notes

On FAIL: one automatic retry. If still FAIL: output delivered with issues prepended — never silently blocked.

---

## Guardrails

| What Claude never does | Why |
|---|---|
| Delete files | Uses `archive/` instead |
| Overwrite supervisor log | Append-only — full audit trail |
| Invent citations or quotes | Quotes must be verbatim with page number; keys from `.bib` only |
| Proceed past a failed workflow step | Surfaces error, stops, waits for user |
| Run git commands | No git operations without explicit user instruction |
| Fabricate figure content | IMAGE-ONLY figures flagged; user provides screenshot |

---

## Requirements

- **Claude Code** (with plugin support)
- **Python 3** with: `numpy`, `scipy`, `pandas`, `matplotlib`, `networkx`
- **PDFs with text layer** (scanned-only PDFs need OCR — e.g. Adobe Acrobat, Tesseract)
- Internet connection for fact-checking (WebSearch) and DOI lookup (CrossRef)

---

## Plugin internals

```
sra/
├── .claude-plugin/
│   └── plugin.json        ← manifest: declares all skills, agents, workflows
├── skills/                ← 18 user-invokable skills (Markdown)
│   ├── research-workspace/
│   ├── paper-digest/
│   ├── citation-manager/
│   ├── source-finder/
│   ├── literature-review/
│   ├── thesis-writing/
│   ├── data-analysis/
│   ├── simulation/
│   ├── visualization/
│   ├── argument-map/
│   ├── methodology-check/
│   ├── fact-check/
│   ├── critical-review/
│   ├── academic-proofread/
│   ├── peer-review/
│   ├── supervisor-log/
│   ├── mentor/
│   └── learn/
├── agents/                ← 11 internal agents (dispatched by skills only)
│   ├── final-reviewer.md
│   ├── paper-reader.md
│   ├── lit-reviewer.md
│   ├── fact-checker.md
│   ├── data-interpreter.md
│   ├── simulator.md
│   ├── visualizer.md
│   ├── argument-mapper.md
│   ├── methodology-checker.md
│   ├── peer-reviewer.md
│   └── mentor.md
└── workflows/             ← 9 skill chains (Markdown)
    ├── onboard/
    ├── ingest-paper/
    ├── ingest-bulk/
    ├── find-gap/
    ├── write-litreview/
    ├── analyze-data/
    ├── run-simulation/
    ├── pre-supervisor/
    └── submission-prep/
```

Agents are never called directly by the user. Skills are the only API surface. Workflows orchestrate skills — no new logic of their own.

---

## Built for

- Researchers at any stage — PhD, MSc, postdoc, independent
- Academic writers producing conference papers, journal articles, or theses
- Anyone running literature reviews, data studies, or simulation experiments
- Teams where one person manages a large body of source material

---

_Runs entirely on Claude Code. No cloud storage. No SaaS. Your research stays yours._

---

## License

MIT — free for personal, academic, and commercial use. See [LICENSE](LICENSE).
