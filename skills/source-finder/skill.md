---
name: source-finder
description: Find papers on topic, search literature on X, find sources for X, discover papers about X, find references for research gap.
---

# source-finder

Searches for academic papers on a topic or gap, returns candidates with enough detail to evaluate relevance.

## When to use

Trigger: "find papers on X", "search for literature on X", "find sources for [gap]", called by `ingest-bulk` workflow.

## Steps

1. Parse input — extract topic keywords and any constraints (year range, methodology type, venue type).

2. Construct search queries. Use multiple angles:
   - Core topic terms
   - Methodology terms (e.g., "systematic review", "RCT", "deep learning")
   - Related synonyms

3. Run WebSearch for each query. Target: Google Scholar, Semantic Scholar, PubMed (if bio/med), ACL Anthology (if NLP), IEEE Xplore, ACM DL.

4. For each result, extract:
   - Title
   - Authors
   - Year
   - Venue (journal / conference)
   - Abstract (first 150 words if available)
   - DOI or URL
   - Relevance note: one sentence on why it matches the query

5. Deduplicate by DOI and title.

6. Return ranked candidates list (most relevant first, based on title+abstract match to topic).

7. Ask user: "Which of these should I ingest? (say 'all', list numbers, or 'none')"

8. For each selected paper:
   - If PDF available or downloadable: move to `papers/`, call paper-digest
   - If only DOI/URL: call citation-manager to add the reference, note PDF not available

## Output format

```
Found {N} papers on "{topic}":

1. **{Title}** — {Authors} ({Year})
   Venue: {Journal/Conference}
   DOI: {doi}
   > {Abstract excerpt}
   Relevance: {one sentence}

2. ...
```

## Constraints

- Only return papers from verifiable sources (DOI present, or known academic venue).
- Do not fabricate abstracts. If abstract unavailable, write "Abstract not available — check DOI."
- Year filter: default last 10 years unless user specifies otherwise.
- Return 5–15 candidates. More than 15 → ask user to narrow topic.
