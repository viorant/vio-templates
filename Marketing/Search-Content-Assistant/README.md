# Search Content Assistant

Plan keyword coverage and draft search-oriented content from supplied research.

## Workflows

- **`keyword-research`** — Group supplied terms by intent and topic. Prioritize groups with documented demand, relevance and competition.
- **`seo-content`** — Write a page outline and draft that answers the searcher's question. Add accurate metadata and relevant internal link suggestions.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Tavily** — `keyword-research`, `seo-content`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect tavily
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the keyword-research workflow. Include your task details and source material here."}'
```
