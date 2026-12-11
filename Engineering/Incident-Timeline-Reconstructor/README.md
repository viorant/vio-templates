# Incident Timeline Reconstructor

Build an evidence-linked incident timeline from issue records and operational logs.

## Workflows

- **`timeline-reconstruction`** — Normalize timestamps to UTC while preserving original offsets. Deduplicate events and distinguish observations from hypotheses. Identify first signal, mitigation and recovery evidence. Record contradictions, time gaps and unanswered questions.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Linear** — `timeline-reconstruction`.
- **PostHog** — `timeline-reconstruction`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect linear
vio connect posthog
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the timeline-reconstruction workflow. Include your task details and source material here."}'
```
