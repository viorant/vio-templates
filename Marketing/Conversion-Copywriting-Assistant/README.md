# Conversion Copywriting Assistant

Draft landing page and advertising copy for a defined audience and offer.

## Workflows

- **`ad-copy`** — Use supplied placement limits to draft distinct hook and offer variants. Label each hypothesis and count characters where limits apply.
- **`landing-page-copy`** — Draft headline, supporting promise, benefits, evidence, objections and call to action. Offer alternatives that test distinct messages.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `ad-copy`, `landing-page-copy`.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the ad-copy workflow. Include your task details and source material here."}'
```
