# Audit Evidence Coverage Reviewer

Check whether each control has current, relevant evidence before an audit.

## Workflows

- **`evidence-coverage`** — Build a control-to-evidence matrix with artifact, date, scope, owner and supporting excerpt. Distinguish missing, stale and insufficient evidence. Give each open item a clear acceptance criterion for the next review.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `evidence-coverage`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect notion
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the evidence-coverage workflow. Include your task details and source material here."}'
```
