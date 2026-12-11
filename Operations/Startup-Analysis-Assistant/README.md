# Startup Analysis Assistant

Analyze company metrics and market evidence to inform founder decisions.

## Workflows

- **`market-research`** — Define the target segment and compare alternatives from supplied sources. State sizing assumptions and identify gaps in evidence.
- **`metrics-analysis`** — Calculate supplied operating measures and compare periods consistently. Flag uncertainty and identify decisions the metrics can inform.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **PostHog** — `metrics-analysis`.
- **Tavily** — `market-research`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect posthog
vio connect tavily
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the market-research workflow. Include your task details and source material here."}'
```
