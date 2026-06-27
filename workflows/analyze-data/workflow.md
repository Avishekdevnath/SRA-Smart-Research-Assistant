---
name: analyze-data
description: Analyze and write up this data, run analysis and add to thesis, analyze my dataset and write results.
---

# analyze-data workflow

## Steps
1. Call `data-analysis` skill with the dataset path.
   - Dispatches data-interpreter agent.
   - Produces analysis report → `output/temp/data-analysis-*.md`, figure → `reference/figures/`.
2. Call `visualization` skill (polish mode) on the generated figure.
   - Produces polished figure → `reference/figures/fig-*-polished.png`.
3. Call `thesis-writing` skill to draft the results section incorporating the analysis and figure.
   - Saves → `output/temp/thesis-results-*.md`.
4. Deliver all outputs.

## Pause on failure
If data-analysis fails (script error): surface to user. Do not proceed.
If visualization fails: surface to user. Do not proceed to thesis-writing — results section would reference a missing figure.
