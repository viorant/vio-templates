# Customer Support Assistant

Assess tickets, draft replies and escalations, and convert resolved cases into help articles.

## Workflows

- **`customer-escalation`** — Package customer impact, timeline, attempted remedies, evidence and the decision needed. Identify the appropriate owner and urgency.
- **`customer-research`** — Compare supplied case records and product references. Cite supporting passages and identify unanswered questions or conflicting claims.
- **`draft-response`** — Acknowledge the reported issue, explain verified findings and give a concrete next step. Leave commitments and timing unknown when unsupported.
- **`kb-article`** — Turn a verified resolution into symptoms, applicability, prerequisites, steps and validation. Remove customer-identifying details.
- **`ticket-triage`** — Assign a category and a priority from impact and urgency. Recommend an owner and distinguish suspected duplicates from confirmed matches.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Atlassian Rovo** — `customer-escalation`, `ticket-triage`.
- **HubSpot** — `customer-escalation`, `customer-research`, `draft-response`, `ticket-triage`. Supply your OAuth app credentials when prompted.
- **Notion** — `customer-research`, `draft-response`, `kb-article`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect atlassian-rovo
vio connect hubspot
vio connect notion
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the customer-escalation workflow. Include your task details and source material here."}'
```
