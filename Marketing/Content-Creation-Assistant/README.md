# Content Creation Assistant

Develop long-form content and adapt it to different publishing formats.

## Workflows

- **`blog-writer`** — Build an outline around reader intent, draft each section with verified support and finish with a suitable next action.
- **`content-repurposer`** — Identify the source's central claims and adapt them into a short post, a newsletter excerpt and a script outline while preserving their meaning.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `blog-writer`, `content-repurposer`.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the blog-writer workflow. Include your task details and source material here."}'
```
