# Release Evidence Gate

Assemble a release decision from pull requests, acceptance checks and unresolved blockers.

## Workflows

- **`gate-review`** — Map the supplied release criteria to issue and pull request evidence for the specified release. Mark passed, failed or unverified and identify missing checks, unresolved blockers and the reviewer decision. Avoid claiming tests ran unless the supplied record confirms the result.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **GitHub** — `gate-review`. Supply your OAuth app credentials when prompted.
- **Linear** — `gate-review`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect github
vio connect linear
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the gate-review workflow. Include your task details and source material here."}'
```
