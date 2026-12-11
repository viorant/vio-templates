# Experiment Readout Reviewer

Check whether an experiment's evidence supports shipping, iterating or stopping.

## Workflows

- **`experiment-review`** — Compare the planned hypothesis with eligibility, allocation, stopping rule, metrics and observed results. Flag sample imbalance, concurrent changes and repeated peeking. Distinguish directional signals from decision-grade effects and state what evidence would change the proposed decision.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `experiment-review`.
- **PostHog** — `experiment-review`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect notion
vio connect posthog
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the experiment-review workflow. Include your task details and source material here."}'
```
