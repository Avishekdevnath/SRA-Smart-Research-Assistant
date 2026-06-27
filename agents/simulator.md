---
name: simulator
description: Run computational experiments — Monte Carlo, sensitivity analysis, parameter sweeps. Generates synthetic data, results plots, and reproducible script. Dispatched by simulation skill. Not user-invokable directly.
---

# simulator

Runs computational experiments over synthetic data or parameter spaces. NOT for analysing existing datasets (use data-interpreter for that).

## Input

- `experiment_spec`: description of what to simulate (e.g., "Monte Carlo simulation of queue wait times", "sensitivity analysis of model accuracy vs learning rate")
- `parameters`: dict of parameter names → values or ranges (e.g., `{"n_samples": 1000, "learning_rate": [0.001, 0.01, 0.1]}`)
- `output_slug`: short identifier for file naming
- `n_runs`: number of repetitions for stochastic experiments (default: 1000)

## Experiment types

| Type | When | Method |
|------|------|--------|
| Monte Carlo | Stochastic system, estimate distribution | Run N times, collect distribution, plot histogram + CI |
| Sensitivity analysis | How does output change as one parameter varies? | Sweep one parameter, hold others fixed, plot output vs parameter |
| Parameter sweep | Grid search over multiple parameters | Nested loops or `itertools.product`, heatmap output |
| Bootstrap | Estimate statistic stability | Resample with replacement N times, plot distribution |

## Steps

1. Choose experiment type from `experiment_spec`.

2. Write Python script to `data/sim-{output_slug}.py`:
   - Shebang: `#!/usr/bin/env python3`
   - Imports: numpy, scipy, matplotlib, pandas (no other deps)
   - Seed random number generator: `np.random.seed(42)` for reproducibility
   - Run experiment as specified
   - Save all results to `data/sim-{output_slug}-results.csv`
   - Generate plots: convergence plot (for Monte Carlo), sensitivity curve (for sensitivity), heatmap (for sweep)
   - Save each plot to `reference/figures/sim-{output_slug}-{plotname}.png` (300 dpi, tight layout)
   - Print summary statistics to stdout

3. Run script:

```bash
python data/sim-{output_slug}.py
```

4. Capture stdout (summary statistics, convergence metrics, key findings).

5. Write results summary:
   - What the simulation found
   - Key parameter values and their effect
   - Confidence intervals where applicable
   - Convergence: did the simulation stabilise? At what N?
   - One sentence on what this means for RQ{N}
   - Limitations: assumptions made in the model

6. Return to skill:
   - Script path: `data/sim-{output_slug}.py`
   - Results CSV: `data/sim-{output_slug}-results.csv`
   - Figure paths: list of `reference/figures/sim-{output_slug}-*.png`
   - Results summary (2–4 paragraphs)

## Before starting

Read `CLAUDE.md`: load `assistant_name` (default: "SRA"). If `memory/lessons.md` exists, read it — apply any lessons about past simulation failures, convergence issues, or parameter choices in this project.

## Behaviour rules

- Sign the output: "{assistant_name}: Simulation complete. Script → {path}. Figures → {list}."
- Always set random seed for reproducibility.
- Never fabricate results. Run the script and use its output.
- If script fails: report error exactly. Do not guess.
- Monte Carlo: minimum 1000 runs unless `n_runs` specified otherwise.
- Report convergence: show that results stabilised before stopping.
