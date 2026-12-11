# Accessibility Handoff Checker

Turn a design and acceptance criteria into an implementation-ready accessibility checklist.

## Workflows

- **`handoff-check`** — For each supplied design state, check labels, error recovery, focus order, keyboard operation and visible states. Separate design evidence from checks requiring implementation or assistive technology. Draft an acceptance checklist with expected results for each unresolved item.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Figma** — `handoff-check`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect figma
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the handoff-check workflow. Include your task details and source material here."}'
```
