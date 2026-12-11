# Support SLA Breach Reviewer

Identify support cases that missed or are approaching a documented service deadline.

## Workflows

- **`sla-review`** — Read the policy and relevant tickets. Calculate elapsed service time using the provided calendar, time zone and pause rules. Distinguish confirmed breaches, at-risk cases and missing timestamps. Produce a prioritized queue with evidence and next ownership.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **HubSpot** — `sla-review`. Supply your OAuth app credentials when prompted.
- **Notion** — `sla-review`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect hubspot
vio connect notion
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the sla-review workflow. Include your task details and source material here."}'
```
