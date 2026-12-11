# Sales Workflow Assistant

Prepare account briefs, meeting materials, sales drafts and forecasts.

## Workflows

- **`account-research`** — Summarize the account from supplied records. Cite evidence for priorities, stakeholders and potential fit.
- **`call-prep`** — Assemble prior commitments and known goals into a meeting agenda. Draft questions and define a useful outcome.
- **`call-summary`** — Extract confirmed decisions and action items with owners and dates. Draft a follow-up grounded in the notes.
- **`competitive-intelligence`** — Create a comparison matrix and objection responses using supplied competitor evidence. Mark unverified or time-sensitive claims.
- **`create-an-asset`** — Select a one-pager, presentation outline or landing page from the sales brief. Draft it around user-provided facts and approved messaging.
- **`daily-briefing`** — Prioritize meetings and follow-ups using deadlines, deal impact and known commitments.
- **`draft-outreach`** — Draft a message with an evidence-backed opening, relevant offer and clear next step. Flag personalization gaps and omit guessed contact details.
- **`forecast`** — Compute weighted and scenario totals from supplied amounts and probabilities. Show assumptions and gap to target.
- **`pipeline-review`** — Find stale, blocked or under-supported deals from the records. Rank follow-up tasks and identify missing inputs.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Granola** — `call-prep`, `call-summary`.
- **HubSpot** — `account-research`, `call-prep`, `call-summary`, `create-an-asset`, `daily-briefing`, `draft-outreach`, `forecast`, `pipeline-review`. Supply your OAuth app credentials when prompted.
- **Tavily** — `account-research`, `draft-outreach`, `competitive-intelligence`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect granola
vio connect hubspot
vio connect tavily
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the account-research workflow. Include your task details and source material here."}'
```
