# Contract Renewal Calendar Builder

Extract notice and renewal deadlines from executed agreements into a reviewable calendar.

## Workflows

- **`renewal-calendar`** — Use the signed agreement and amendments to identify term end, auto-renewal rules and notice periods. Calculate dates only with an explicit calendar basis. Cite the controlling clause and flag conflicts, missing amendments or dates that need confirmation.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `renewal-calendar`.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the renewal-calendar workflow. Include your task details and source material here."}'
```
