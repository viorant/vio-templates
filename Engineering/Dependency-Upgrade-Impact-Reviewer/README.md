# Dependency Upgrade Impact Reviewer

Turn dependency release notes and pinned versions into a migration impact review.

## Workflows

- **`upgrade-review`** — Identify the current and proposed versions from the supplied manifests or repository. Compare published release notes for breaking behavior, runtime requirements and deprecations. Map affected components to a staged migration, rollback condition and regression checklist. Do not execute code or modify the repository.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **GitHub** — `upgrade-review`. Supply your OAuth app credentials when prompted.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the upgrade-review workflow. Include your task details and source material here."}'
```
