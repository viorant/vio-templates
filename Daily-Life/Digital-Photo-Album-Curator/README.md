# Viorant Digital Photo Album Curator

Organize a personal photo selection into a captioned album outline.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Group supplied filenames or image descriptions by event, date and story sequence. Identify redundant shots using the supplied descriptions, propose short captions grounded in known facts and mark unknown people or dates for review.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Make a 12-photo album sequence from these filename descriptions and the trip notes."
}
```
