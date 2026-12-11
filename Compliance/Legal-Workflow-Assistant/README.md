# Legal Workflow Assistant

Organize legal intake, summarize agreement terms and prepare materials for review.

## Workflows

- **`brief`** — Summarize the supplied legal materials with dates, actors, obligations and open questions. Cite the relevant sources.
- **`compliance-check`** — Map the proposed action to supplied requirements, approval steps and evidence. Flag uncertain applicability for review.
- **`legal-response`** — Draft a reply from approved references. Identify unusual requests or missing authority that need a reviewer decision.
- **`legal-risk-assessment`** — Rate each issue by likelihood and impact using the supplied rubric. Explain assumptions, controls and escalation threshold.
- **`meeting-briefing`** — Collect the negotiation positions, deadlines and open decisions into an agenda and follow-up tracker.
- **`review-contract`** — Compare clauses with the supplied playbook. Cite deviations, draft possible revisions and flag negotiation trade-offs.
- **`signature-request`** — Check the final document, parties, signature blocks and sequencing. Prepare a handoff checklist for the authorized sender.
- **`triage-nda`** — Identify changes from approved terms and cite the clauses. Route exceptions or ambiguity for review under the supplied policy.
- **`vendor-check`** — Inventory existing agreements, expiration dates, renewal notices and missing documents. Give a prioritized review list.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `brief`, `compliance-check`, `legal-response`, `legal-risk-assessment`, `meeting-briefing`, `review-contract`, `signature-request`, `triage-nda`, `vendor-check`.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the brief workflow. Include your task details and source material here."}'
```
