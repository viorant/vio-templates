# Vendor Security Questionnaire Reviewer

Review vendor security answers against requested controls and supporting evidence.

## Workflows

- **`questionnaire-review`** — Classify each answer as supported, partial, unsupported or out of scope. Cite the relevant document or statement and distinguish policy claims from implementation evidence. Draft focused follow-up requests and prepare unresolved items for the designated reviewer.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `questionnaire-review`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect notion
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the questionnaire-review workflow. Include your task details and source material here."}'
```
