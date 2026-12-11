# Community Management Assistant

Plan community engagement and prepare consistent moderation responses.

## Workflows

- **`engagement-plan`** — Segment members by needs and activity. Propose discussion prompts and events with owners, cadence and measures of participation.
- **`moderation-guide`** — Compare the reported behavior with the supplied rules. Document evidence, propose a proportionate response and draft a private explanation.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Slack** — `engagement-plan`, `moderation-guide`. Supply your OAuth app credentials when prompted.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect slack
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the engagement-plan workflow. Include your task details and source material here."}'
```
