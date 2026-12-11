# Viorant Service Delivery Status Note

Draft a client status note from the provider’s confirmed delivery updates.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Cover confirmed completions, visible progress and commitments due before the next update. State risks and decisions the customer needs to make. Identify unstated dates and owners as pending, and avoid implying that unconfirmed work is complete.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Draft a five-line client note: first review completed, client approval pending, final delivery depends on approval by Friday."
}
```
