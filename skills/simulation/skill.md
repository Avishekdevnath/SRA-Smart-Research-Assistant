---
name: simulation
description: Simulate X, run sensitivity analysis, Monte Carlo simulation, parameter sweep, run computational experiment, model simulation, bootstrap analysis.
---

# simulation

Runs computational experiments and returns results + plots ready for thesis inclusion. Dispatches simulator agent.

## When to use

Trigger: "simulate X", "run sensitivity analysis of X", "Monte Carlo simulation", "parameter sweep over X", "how does Y change as X varies". Called by `run-simulation` workflow.

**Boundary:** For synthetic data / parameter exploration only. For analysing a real existing dataset, use `data-analysis` skill.

## Steps

1. Parse experiment description. Identify:
   - Experiment type (Monte Carlo / sensitivity / sweep / bootstrap)
   - Parameters and their ranges
   - What metric to measure
   - Which RQ this supports

2. If parameters ambiguous: ask user to specify ranges before proceeding.

3. Generate `output_slug` from experiment type + metric (e.g., "montecarlo-queue-wait").

4. Dispatch simulator agent with: `experiment_spec`, `parameters`, `output_slug`, `n_runs` (default 1000).

5. Receive from agent: script path, results CSV, figure paths, results summary.

6. Assemble simulation report:

```markdown
# Simulation Report: {experiment_spec}
Date: {YYYY-MM-DD}
RQ: {relevant RQ}
Runs: {n_runs}
Seed: 42

## Results

{results summary from agent}

## Figures

{list of figures with LaTeX includegraphics commands}

## Reproducibility

Script: `data/sim-{output_slug}.py`
Results CSV: `data/sim-{output_slug}-results.csv`
Run with: `python data/sim-{output_slug}.py`
```

7. Save report → `output/temp/sim-{output_slug}-{YYYYMMDDHHmm}.md`
8. Pass through final-reviewer.
9. Deliver. Tell user: "Copy the results summary into your results section using thesis-writing skill."

## Error handling

- Agent script fails: show error, ask user to adjust parameters.
- No convergence: warn "Simulation did not converge at {n_runs} runs — consider increasing n_runs."
