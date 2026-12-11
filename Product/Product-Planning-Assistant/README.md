# Product Planning Assistant

Draft product specs, prioritize roadmaps and synthesize research and metrics.

## Workflows

- **`competitive-brief`** — Compare product capabilities and positioning for a shared use case. Record evidence dates and gaps for follow-up.
- **`metrics-review`** — Check metric definitions and time windows, explain changes with available evidence and list competing hypotheses.
- **`product-brainstorming`** — Frame a user problem and constraints. Generate alternatives and propose small tests for the riskiest assumptions.
- **`roadmap-update`** — Rank candidate initiatives using value, effort, dependencies and confidence. Explain what moves and the effects on commitments.
- **`sprint-planning`** — Compare prioritized work with available capacity. Identify dependencies, acceptance criteria and work to defer.
- **`stakeholder-update`** — Write a concise status report with shipped outcomes, decisions, risks and specific asks.
- **`synthesize-research`** — Group feedback into themes by cohort and context. Cite representative observations and separate evidence from interpretation.
- **`write-spec`** — State the problem, goals, requirements and acceptance criteria. Include edge cases, measurement and unresolved decisions.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Linear** — `roadmap-update`, `sprint-planning`, `stakeholder-update`, `write-spec`.
- **Notion** — `write-spec`, `product-brainstorming`, `synthesize-research`.
- **PostHog** — `metrics-review`.
- **Tavily** — `competitive-brief`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect linear
vio connect notion
vio connect posthog
vio connect tavily
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the competitive-brief workflow. Include your task details and source material here."}'
```
