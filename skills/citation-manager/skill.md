---
name: citation-manager
description: Add citation, manage references, find reference on topic, add to bibliography, update refs.bib, deduplicate citations, format bibliography entry.
---

# citation-manager

Maintains `reference/refs.bib`. Adds, finds, deduplicates, and formats BibTeX entries.

## Operations

### Add citation

Triggered by: "add citation", "add this reference", citation details provided, or called by another skill after finding a source.

Steps:
1. Parse input — accept DOI, URL, title+author+year, or full BibTeX.
2. Generate BibTeX key: `{FirstAuthorSurname}{Year}{FirstWordOfTitle}` (e.g., `Smith2023Deep`). If collision, append `a`, `b`, etc.
3. If DOI provided: fetch metadata via `https://doi.org/{doi}` (Accept: application/x-bibtex).
4. Format as BibTeX entry. Required fields by type:
   - `@article`: author, title, journal, year, volume, pages, doi
   - `@inproceedings`: author, title, booktitle, year, pages, doi
   - `@book`: author, title, publisher, year, isbn
   - `@misc`: author, title, year, url, note="Accessed: YYYY-MM-DD"
5. Check `reference/refs.bib` for duplicate DOI or identical title+author. If found, report duplicate — do not add.
6. Append to `reference/refs.bib`. Create file if it does not exist.
7. Return BibTeX key to caller.

### Find citation

Triggered by: "find reference on X", "do I have a ref for X", "cite something about X"

Steps:
1. Read `reference/refs.bib`.
2. Search by keyword in title, abstract, keywords fields.
3. Return matching entries with their BibTeX keys.

### Deduplicate

Triggered by: "deduplicate references", "clean up refs.bib"

Steps:
1. Read all entries.
2. Group by DOI (exact match) and by title+year (fuzzy — flag, do not auto-delete).
3. Report duplicates. Ask user which to keep before removing.

## Output

Always confirm: "Added `{key}` to reference/refs.bib."
Return key for use in `\cite{key}` in LaTeX.

## Tools required

- WebFetch: for DOI metadata lookup via `https://doi.org/{doi}` (Accept: application/x-bibtex)
- Read/Write: for reading and updating `reference/refs.bib`

## Error handling

- DOI fetch fails (WebFetch unavailable or DOI not found) → ask user to provide BibTeX manually.
- No refs.bib → create it with comment header: `% MSc Research Bibliography`.
