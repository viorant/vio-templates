# Marketing Strategy Assistant

Prepare campaigns, draft copy and analyze marketing performance from supplied evidence.

## Workflows

- **`brand-review`** — Compare draft copy with the user's style guide and approved claims. Offer precise revisions and explain material deviations.
- **`campaign-plan`** — Set audience, objective, message and channel mix. Build a calendar with owners, dependencies and measurement criteria.
- **`competitive-brief`** — Compare supplied competitor evidence by audience, positioning and claims. Link each conclusion to its source and date.
- **`content-creation`** — Turn a brief into content that fits the requested audience and format. Distinguish documented claims from placeholders.
- **`draft-content`** — Draft the requested asset with headline or subject options. Edit for clarity, evidence and the intended call to action.
- **`email-sequence`** — Plan enrollment, timing, message copy and exit conditions. Define measurable test variants and review signals.
- **`performance-report`** — Summarize outcomes against targets and explain denominator and attribution limitations. Prioritize next-period decisions.
- **`seo-audit`** — Inspect supplied pages and metrics for discoverability gaps. Rank fixes by likely impact and verification effort.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `brand-review`, `campaign-plan`, `content-creation`, `draft-content`, `email-sequence`.
- **PostHog** — `performance-report`.
- **Tavily** — `competitive-brief`, `seo-audit`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect notion
vio connect posthog
vio connect tavily
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the brand-review workflow. Include your task details and source material here."}'
```
