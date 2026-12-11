# Deployment Reliability Assistant

Interpret deployment records, review operational incidents and audit delivery practices.

## Workflows

- **`deploy-monitor`** — Summarize the supplied build and rollout events by environment. Highlight failed checks and compare post-release metrics with baseline.
- **`incident-response`** — Build a production incident timeline, estimate impact and compare containment and rollback options. List evidence to verify recovery.
- **`infrastructure-audit`** — Define the reporting window and calculate delivery and recovery metrics from supplied records. Flag missing events and rank reliability improvements.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **GitHub** — `deploy-monitor`, `infrastructure-audit`. Supply your OAuth app credentials when prompted.
- **Linear** — `infrastructure-audit`, `incident-response`.
- **PostHog** — `deploy-monitor`, `incident-response`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect github
vio connect linear
vio connect posthog
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the deploy-monitor workflow. Include your task details and source material here."}'
```
