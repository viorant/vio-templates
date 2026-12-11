# Viorant Community Feedback Deduplicator

Group repeated product feedback into traceable threads without inflating demand.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Group messages by requested outcome and underlying issue. Preserve original identifiers and count unique submitters when supported by the data. Keep genuinely distinct requests separate and highlight representative evidence for each cluster.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Group these 12 forum posts about exports and provide unique submitter counts where IDs are available."
}
```
