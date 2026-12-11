# Growth Experiment Assistant

Plan growth experiments and diagnose conversion funnel changes.

## Workflows

- **`experiment-design`** — State a falsifiable hypothesis, success and guardrail metrics, audience and stopping rules. Document risks and launch criteria.
- **`funnel-analysis`** — Define consistent stages and denominators. Break out drop-offs by supplied segments and separate trends from tracking issues.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **PostHog** — `experiment-design`, `funnel-analysis`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect posthog
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the experiment-design workflow. Include your task details and source material here."}'
```
