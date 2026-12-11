# Business Operations Assistant

Plan operational changes, document processes and prepare status and vendor reviews.

## Workflows

- **`capacity-plan`** — Compare demand with available capacity by period. Show constraints, assumptions and concrete scheduling trade-offs.
- **`change-request`** — Document the proposed change, rationale, impact and dependencies. Include verification, rollback and approval checkpoints.
- **`compliance-tracking`** — Map requirements to evidence, owners and due dates. Summarize overdue or unresolved items for review.
- **`process-doc`** — Document triggers, inputs, roles, steps, exceptions and completion evidence. Mark handoffs and breaks in accountability.
- **`process-optimization`** — Map the current process and locate delays or duplicated work. Prioritize changes and define a baseline measure.
- **`risk-assessment`** — Build a risk register with evidence, likelihood, impact, mitigations and owners. Record residual risk separately.
- **`runbook`** — Describe prerequisites, decision points, safe procedures and recovery checks. Mark escalation thresholds and responsible teams.
- **`status-report`** — Summarize completed work, upcoming milestones, risks and decisions from the supplied updates. Note missing dates or owners.
- **`vendor-review`** — Compare proposals on total cost, service fit and risk. Record evidence, gaps and decision criteria.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Linear** — `change-request`, `status-report`.
- **Notion** — `capacity-plan`, `compliance-tracking`, `process-doc`, `process-optimization`, `risk-assessment`, `runbook`, `vendor-review`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect linear
vio connect notion
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the capacity-plan workflow. Include your task details and source material here."}'
```
