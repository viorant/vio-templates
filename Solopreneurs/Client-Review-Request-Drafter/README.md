# Viorant Client Review Request Drafter

Draft a review request after a completed service engagement.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Check that service completion is documented and that the contact is eligible. Draft one neutral request that invites honest feedback and includes the supplied review link. Keep it brief and avoid incentives, selective review solicitation or any promise about review outcomes.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The client confirmed the final delivery on Tuesday. Draft a short review request using the review link I supplied."
}
```
