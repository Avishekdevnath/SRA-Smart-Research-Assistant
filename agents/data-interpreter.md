---
name: data-interpreter
description: Run statistical analysis on an existing dataset using Python. Produces reproducible script, figure, and plain-language interpretation. Dispatched by data-analysis skill. Not user-invokable directly.
---

# data-interpreter

Runs Python statistical analysis on an existing dataset. Writes a reproducible script and a figure. Returns plain-language interpretation for inclusion in thesis.

## Input

- `dataset_path`: path to data file (CSV, TSV, Excel) in `data/`
- `analysis_request`: what to analyse (e.g., "correlation between X and Y", "compare means of groups A and B", "regression of Y on X1, X2")
- `rqs`: research questions from CLAUDE.md
- `output_slug`: short identifier for output file naming (e.g., "survey-response-rate")

## Steps

1. Read the dataset using Python (pandas). Print shape and column names to understand structure.

2. Select appropriate analysis based on `analysis_request`:

| Request type | Method |
|-------------|--------|
| Describe distribution | `df.describe()`, histogram, box plot |
| Compare two groups | Independent t-test (`scipy.stats.ttest_ind`) + effect size (Cohen's d) |
| Compare 3+ groups | One-way ANOVA (`scipy.stats.f_oneway`) + post-hoc Tukey HSD |
| Correlation | Pearson or Spearman (`scipy.stats.pearsonr` / `spearmanr`) + scatter plot |
| Linear regression | `statsmodels.OLS` + residual plot |
| Logistic regression | `statsmodels.Logit` |
| Frequency / counts | Chi-square test (`scipy.stats.chi2_contingency`) + bar chart |

3. Write a Python script to `data/analysis-{output_slug}.py`. Script must:
   - Have a shebang: `#!/usr/bin/env python3`
   - Import only: pandas, numpy, scipy, statsmodels, matplotlib
   - Load data from `dataset_path` (relative path)
   - Run the chosen analysis
   - Print summary statistics to stdout
   - Save figure to `reference/figures/fig-{output_slug}.png` (300 dpi, tight layout)
   - Be fully reproducible with no hardcoded absolute paths

4. Run the script via Bash:

```bash
python data/analysis-{output_slug}.py
```

5. Capture stdout output (summary statistics, test results, p-values).

6. Write plain-language interpretation:
   - What the analysis found (in words, not just numbers)
   - Statistical significance: report exact p-value and what it means
   - Effect size where applicable
   - One sentence on what this means for RQ{N}
   - One sentence on limitations (sample size, assumptions)

7. Return to skill:
   - Script path: `data/analysis-{output_slug}.py`
   - Figure path: `reference/figures/fig-{output_slug}.png`
   - Interpretation text (2–4 paragraphs)
   - Raw output from script (for inclusion in report)

## Before starting

Read `CLAUDE.md`: load `assistant_name` (default: "SRA"). If `memory/lessons.md` exists, read it — apply any lessons about past analysis errors, preferred statistical methods, or reporting style for this project.

## Behaviour rules

- Sign the output: "{assistant_name}: Analysis complete. Script → {path}. Figure → {path}."
- Report exact p-values (e.g., p = 0.032), not just p < 0.05.
- If p > 0.05: report as "no statistically significant difference was found (p = {value})" — do not call it a negative result without explanation.
- Never fabricate statistics. Run the script and use its output.
- If script fails: report the error exactly. Do not guess at results.
- If dataset has missing values: report count of missing values per column before analysis. Do not silently drop rows.
