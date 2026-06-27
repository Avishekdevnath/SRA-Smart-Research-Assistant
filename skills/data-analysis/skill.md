---
name: data-analysis
description: Analyze this data, run analysis on CSV, analyze dataset, statistical analysis, run stats on this file, compare groups, correlation analysis, regression analysis.
---

# data-analysis

Runs statistical analysis on an existing dataset. Dispatches data-interpreter agent. Produces a figure, a reproducible script, and a results writeup ready for inclusion in the thesis.

## When to use

Trigger: "analyze this data", "run analysis on [file]", "compare groups in [dataset]", "correlation between X and Y", "regression of Y on X". Called by `analyze-data` workflow.

**Boundary:** Use for analysis of REAL existing data. For synthetic data / parameter sweeps, use `simulation` skill.

## Steps

1. Confirm dataset path exists in `data/`. If user dropped a file, move it to `data/` first.
2. Ask user what to analyse if not specified: "What would you like to know from this dataset? (e.g., compare groups, find correlations, regression)"
3. Read `CLAUDE.md` for RQs — ask user which RQ this analysis relates to.
4. Generate `output_slug` from dataset name + analysis type (e.g., "survey-group-comparison").
5. Dispatch data-interpreter agent with: `dataset_path`, `analysis_request`, `rqs`, `output_slug`.
6. Receive from agent: script path, figure path, interpretation, raw output.
7. Assemble results report:

```markdown
# Analysis Report: {analysis_request}
Dataset: {dataset_path}
Date: {YYYY-MM-DD}
RQ: {relevant RQ}

## Results

{interpretation text from agent}

## Figure

Figure saved to: `reference/figures/fig-{output_slug}.png`
LaTeX: `\includegraphics{reference/figures/fig-{output_slug}.png}`

## Raw Output

{stdout from Python script}

## Script

Reproducible script: `data/analysis-{output_slug}.py`
Run with: `python data/analysis-{output_slug}.py`
```

8. Save report → `output/temp/data-analysis-{output_slug}-{YYYYMMDDHHmm}.md`
9. Pass through final-reviewer.
10. Deliver. Tell user: "Copy the interpretation into your results section using thesis-writing skill. Figure is ready at reference/figures/."

## Error handling

- Dataset not found in `data/`: ask user to place it there first.
- Agent returns script error: show error to user, ask whether to retry with adjusted analysis.
