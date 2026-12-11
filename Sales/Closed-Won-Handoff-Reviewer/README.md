# Closed-Won Handoff Reviewer

Turn deal evidence into an implementation handoff with owners and unresolved promises.

## Workflows

- **`handoff-review`** — Compare the referenced deal, meeting notes and signed scope. Summarize buyer goals, promised deliverables, constraints, milestones and stakeholders. Flag conflicting or unconfirmed commitments with their sources and identify decisions for the kickoff.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Granola** — `handoff-review`.
- **HubSpot** — `handoff-review`. Supply your OAuth app credentials when prompted.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect granola
vio connect hubspot
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the handoff-review workflow. Include your task details and source material here."}'
```
