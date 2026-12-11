# Recruiting Workflow Assistant

Prepare structured interviews and summarize candidate evidence against job requirements.

## Workflows

- **`interview-prep`** — Draft job-related questions and scoring anchors. Make the evaluation process comparable across candidates.
- **`resume-screening`** — Map stated experience to objective job criteria and flag information gaps. Leave decisions to the reviewer and exclude protected traits and proxies.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `interview-prep`, `resume-screening`.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the interview-prep workflow. Include your task details and source material here."}'
```
