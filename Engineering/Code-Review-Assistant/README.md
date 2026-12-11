# Code Review Assistant

Review code changes and architecture for defects, maintainability, and design trade-offs.

## Workflows

- **`architecture-review`** — Map components, trust boundaries and dependencies from the design. Identify failure modes and scalability limits, then rank design changes by impact and cost.
- **`code-review`** — Tie each finding to a changed line, describe its impact and propose a fix. Separate blockers from suggestions and note missing test coverage.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **GitHub** — `code-review`, `architecture-review`. Supply your OAuth app credentials when prompted.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect github
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the architecture-review workflow. Include your task details and source material here."}'
```
