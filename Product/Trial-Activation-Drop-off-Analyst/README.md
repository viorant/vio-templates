# Trial Activation Drop-off Analyst

Find where trial users stall and identify evidence-backed onboarding experiments.

## Workflows

- **`activation-diagnosis`** — Compare completed trial cohorts with consistent eligibility and observation windows. Show rates and denominators at each activation step. Flag tracking gaps and small samples. Propose two experiments tied to observed bottlenecks and define success and guardrail metrics.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **PostHog** — `activation-diagnosis`.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the activation-diagnosis workflow. Include your task details and source material here."}'
```
