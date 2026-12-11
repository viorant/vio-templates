# Writing and Editing Assistant

Draft and revise prose for a specified audience, purpose and format.

## Workflows

- **`draft-assist`** — Build a structure from the brief, draft in the requested voice and flag missing claims or references.
- **`edit-review`** — Prioritize substantive and line-level edits. Explain changes while preserving the author's intended meaning.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `draft-assist`, `edit-review`.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the draft-assist workflow. Include your task details and source material here."}'
```
