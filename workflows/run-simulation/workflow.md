---
name: run-simulation
description: Run simulation and write up results, simulate X and add to thesis, run experiment and write results section.
---

# run-simulation workflow

## Steps
1. Call `simulation` skill with experiment spec and parameters.
   - Dispatches simulator agent.
   - Produces simulation report → `output/temp/sim-*.md`, figures → `reference/figures/`.
2. Call `visualization` skill (polish mode) on generated figures.
   - Produces polished figures → `reference/figures/sim-*-polished.png`.
3. Call `thesis-writing` skill to draft results section incorporating simulation results.
   - Saves → `output/temp/thesis-results-*.md`.
4. Deliver all outputs.

## Pause on failure
If simulation script fails: surface to user. Do not proceed.
If visualization fails: surface to user. Do not proceed to thesis-writing — results section would reference missing figures.
