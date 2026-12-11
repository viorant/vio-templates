# Metric Definition Reconciler

Explain why dashboards disagree by comparing definitions and source evidence.

## Workflows

- **`metric-reconciliation`** — Compare the cited definitions and saved query filters for grain, cohort, time zone, deduplication, attribution and late events. Quantify only differences supported by supplied or retrieved totals. Produce a discrepancy ledger and a proposed shared definition.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `metric-reconciliation`.
- **PostHog** — `metric-reconciliation`.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the metric-reconciliation workflow. Include your task details and source material here."}'
```
