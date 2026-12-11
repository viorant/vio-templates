# Project Planning Assistant

Break projects into deliverables and make dependencies and risks visible.

## Workflows

- **`project-breakdown`** — Decompose scope into deliverables and milestones. Record owners, estimates, dependencies and the likely critical path.
- **`risk-register`** — Describe each risk, its triggers and potential impact. Assign a mitigation, owner and review date.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Linear** — `project-breakdown`, `risk-register`.
- **Notion** — `project-breakdown`, `risk-register`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect linear
vio connect notion
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the project-breakdown workflow. Include your task details and source material here."}'
```
