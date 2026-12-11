# Product Design Assistant

Review product designs, develop design system guidance and prepare developer handoffs.

## Workflows

- **`accessibility-review`** — Assess the supplied design against applicable accessibility criteria. Record evidence, fixes and checks requiring keyboard or assistive technology testing.
- **`design-critique`** — Review hierarchy, affordances and consistency against the intended user journey. Prioritize changes and identify assumptions for user testing.
- **`design-handoff`** — Specify layout, tokens, responsive behavior, states, interactions and acceptance checks. Mark values that require measurement.
- **`design-system`** — Inventory components, variants and tokens. Identify duplication and propose a migration path with compatibility notes.
- **`research-synthesis`** — Cluster findings by theme, cite representative evidence and record contradictions. Prioritize opportunities by confidence and impact.
- **`user-research`** — Define research questions and a sampling plan. Draft a neutral discussion guide and specify how findings will be coded.
- **`ux-copy`** — Write action labels, instructions and status messages for each state. Keep terminology consistent and make recovery steps clear.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Figma** — `accessibility-review`, `design-critique`, `design-handoff`, `design-system`, `ux-copy`.
- **Notion** — `research-synthesis`, `user-research`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect figma
vio connect notion
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the accessibility-review workflow. Include your task details and source material here."}'
```
