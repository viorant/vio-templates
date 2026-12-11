# Quality Assurance Planning Assistant

Draft test plans and clear reports for functional defects.

## Workflows

- **`bug-report`** — Record environment, expected and observed behavior, evidence and impact. Describe repeatable steps for ordinary functional defects and route security issues via defensive triage.
- **`test-plan`** — Map requirements to scenarios, edge conditions and expected results. State test data, environments and release exit criteria.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Atlassian Rovo** — `test-plan`, `bug-report`.
- **GitHub** — `test-plan`. Supply your OAuth app credentials when prompted.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect atlassian-rovo
vio connect github
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the bug-report workflow. Include your task details and source material here."}'
```
