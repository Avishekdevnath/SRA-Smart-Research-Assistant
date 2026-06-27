---
name: visualization
description: Visualize X, make diagram of Y, polish this figure, create flowchart, make concept map, create framework diagram, publication quality figure, make this plot look better.
---

# visualization

Creates publication-quality figures — either polishing existing rough plots or generating conceptual diagrams. Dispatches visualizer agent.

## When to use

Trigger: "visualize X", "make diagram of Y", "polish this figure", "create flowchart", "make a concept map", "draw a framework diagram", "make this plot publication quality". Called by `analyze-data` and `run-simulation` workflows.

**Boundary:** For PRESENTATION only — polish existing plots or create non-data diagrams. Does NOT run statistics. If you want to analyse data and plot results, use `data-analysis` skill.

Decision rule:
- "Make a plot of [raw data]" → use `data-analysis` skill
- "Polish this existing figure" → use this skill (polish mode)
- "Create a diagram showing [concept]" → use this skill (diagram mode)

## Steps

### Polish mode

Triggered by: "polish this figure", "make this plot publication quality", "improve this graph", path to existing figure provided.

1. Confirm figure path exists in `reference/figures/` or `output/temp/`.
2. Ask user: target venue (journal / thesis / presentation)?
3. Generate `output_slug` from input filename.
4. Dispatch visualizer agent: `viz_type: polish`, `input_path`, `output_slug`, `target`.
5. Receive polished figure path.
6. Confirm: "Polished figure saved to reference/figures/fig-{output_slug}-polished.png"
7. Provide LaTeX snippet: `\includegraphics[width=\linewidth]{reference/figures/fig-{output_slug}-polished.png}`

### Diagram mode

Triggered by: "create flowchart", "make concept map", "draw framework diagram", description of diagram provided.

1. Ask user: what should the diagram show? (if not already specified)
2. Ask: target venue (journal / thesis / presentation)?
3. Generate `output_slug` from diagram type + topic (e.g., "flowchart-data-pipeline").
4. Dispatch visualizer agent: `viz_type: diagram`, `description`, `output_slug`, `target`.
5. Receive diagram path.
6. Confirm: "Diagram saved to reference/figures/diagram-{output_slug}.png"
7. Provide LaTeX snippet: `\includegraphics[width=\linewidth]{reference/figures/diagram-{output_slug}.png}`

## Notes

- No final-reviewer for visualization (output is an image file, not prose — QC is visual).
- User should inspect figure before using in thesis.
- All figures land in `reference/figures/` for stable LaTeX paths.
