# Viorant Search Content Refresh Prioritizer

Rank existing pages for a refresh using search and content evidence.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Compare page-level clicks, position, conversion relevance and decay over equal windows. Rank plausible refresh candidates by expected relevance and effort using the caller’s criteria, and identify the update opportunity for each. Leave pages with insufficient data unranked.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Prioritize the five pages in this export. Include ranking opportunity, conversion relevance and the refresh hypothesis."
}
```
