# Defensive Threat Intelligence Assistant

Summarize supplied advisories and prioritize remediation for affected systems.

## Workflows

- **`threat-briefing`** — Summarize advisory sources and dates. Compare impacted versions with supplied inventory and prioritize patching and monitoring.
- **`vulnerability-assessment`** — Assess exposure from advisory and inventory evidence. Report affected assets, uncertainty, mitigations and verification through version and configuration checks.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Tavily** — `threat-briefing`, `vulnerability-assessment`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect tavily
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the threat-briefing workflow. Include your task details and source material here."}'
```
