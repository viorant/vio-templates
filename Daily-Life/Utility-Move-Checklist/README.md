# Viorant Utility Move Checklist

Organize household utility transfer steps and target dates for a move.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Use move-in and move-out dates and the providers’ stated lead times to list start, stop and meter-reading steps. Keep old and new addresses distinct. Flag missing account or provider information without requesting credentials.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "I move in on July 8. My electric provider requests five business days’ notice and the landlord asks for a final meter reading."
}
```
