# People Operations Assistant

Draft people operations materials and summarize supplied workforce data for review.

## Workflows

- **`comp-analysis`** — Compare role level, location and pay components against supplied ranges. Explain data gaps and flag inconsistent placement for review.
- **`draft-offer`** — Draft an offer from approved compensation and employment terms. Mark missing terms and list items requiring review before release.
- **`interview-prep`** — Create role-relevant questions and evidence-based scoring anchors. Use the same rubric across interviews.
- **`onboarding`** — Plan first-day access, role orientation and learning milestones. Identify dependencies, owners and confirmation points.
- **`org-planning`** — Map current responsibilities and capacity to target needs. Compare staffing scenarios and record assumptions.
- **`people-report`** — Summarize aggregate workforce measures with denominators and dates. Suppress small groups where disclosure would identify individuals.
- **`performance-review`** — Organize documented outcomes and relevant observations against role expectations. Separate evidence gaps from development suggestions.
- **`policy-lookup`** — Answer with quotations from current supplied policy excerpts. Flag ambiguity and refer exceptions to the designated owner.
- **`recruiting-pipeline`** — Summarize counts, stage transitions and bottlenecks. Suggest coordination follow-ups without deciding candidate outcomes.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `comp-analysis`, `draft-offer`, `interview-prep`, `onboarding`, `org-planning`, `people-report`, `performance-review`, `policy-lookup`, `recruiting-pipeline`.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the comp-analysis workflow. Include your task details and source material here."}'
```
