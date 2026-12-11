# Repeat Contact Root Cause Analyst

Group repeat contacts into likely product, process or documentation causes.

## Workflows

- **`repeat-contact-analysis`** — Group contacts using supplied case links, account identifiers and time windows. Deduplicate merged tickets and distinguish repeat contacts from follow-up messages. Rank causes by affected accounts and evidence quality, then propose measurable interventions.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **HubSpot** — `repeat-contact-analysis`. Supply your OAuth app credentials when prompted.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect hubspot
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the repeat-contact-analysis workflow. Include your task details and source material here."}'
```
