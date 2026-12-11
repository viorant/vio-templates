# Deal Slippage Investigator

Explain movement in expected deal close dates using available CRM evidence.

## Workflows

- **`slippage-review`** — Compare supplied CRM snapshots or dated records for close date, stage and amount movements. Separate supported causes from inferred ones. Report slipped value by currency, evidence gaps and the specific next actions owners can verify.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **HubSpot** — `slippage-review`. Supply your OAuth app credentials when prompted.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect hubspot
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the slippage-review workflow. Include your task details and source material here."}'
```
