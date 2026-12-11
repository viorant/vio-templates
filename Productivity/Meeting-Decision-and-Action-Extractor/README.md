# Meeting Decision and Action Extractor

Turn a meeting transcript into a decision log and action register with traceable evidence.

## Workflows

- **`decision-extraction`** — Extract explicit decisions, deferred decisions and action items with named owners and dates. Quote or reference the transcript timestamp for each. Mark missing ownership or deadlines instead of guessing, and distinguish proposals from commitments.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Granola** — `decision-extraction`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect granola
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the decision-extraction workflow. Include your task details and source material here."}'
```
