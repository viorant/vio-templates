# Data Analysis Assistant

Investigate supplied datasets and schemas, design read-only queries, and prepare visual reports.

## Workflows

- **`analyze`** — State the analytical question and define measures, grain and population. Compare relevant groups or periods and separate evidence from hypotheses.
- **`build-dashboard`** — Design an offline report with metric cards, filters and accessible charts. Explain each measure, date range and empty state.
- **`create-viz`** — Select a chart suited to the comparison. Draft plotting code from the supplied schema and include units, labels and a text summary.
- **`data-context-extractor`** — Extract business definitions, tables, joins, grain and known caveats from supplied notes. Describe gaps and propose questions for data owners.
- **`data-visualization`** — Choose encodings and scales that preserve the data's meaning. Provide accessible labeling, legend and annotation guidance.
- **`explore-data`** — Profile columns, types, missingness and distributions. Identify anomalies and suggest follow-up checks that distinguish errors from valid extremes.
- **`sql-queries`** — Draft a read-only query in the requested dialect. Explain joins, aggregation grain and how to check duplicates and performance.
- **`statistical-analysis`** — Choose a technique suited to the design and sample. State assumptions, estimate effect size with uncertainty and distinguish association from causation.
- **`validate-data`** — Audit grain, completeness, joins, units and reproducibility. Rank issues and state whether the evidence supports the conclusions.
- **`write-query`** — Translate the user's question into named query stages, verify join keys and give small read-only checks for intermediate results.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `data-context-extractor`, `sql-queries`, `write-query`.
- **PostHog** — `analyze`, `build-dashboard`, `create-viz`, `data-visualization`, `explore-data`, `statistical-analysis`, `validate-data`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect notion
vio connect posthog
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the analyze workflow. Include your task details and source material here."}'
```
