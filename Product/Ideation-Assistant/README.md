# Ideation Assistant

Generate options for a problem and compare them against explicit criteria.

## Workflows

- **`brainstorm`** — Restate the problem and constraints. Generate varied ideas, cluster related concepts and identify assumptions worth testing.
- **`idea-evaluation`** — Define criteria and weights with the user context. Compare options with reasons and propose a small validation experiment.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `brainstorm`, `idea-evaluation`.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the brainstorm workflow. Include your task details and source material here."}'
```
