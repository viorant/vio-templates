# Viorant Event Invitation RSVP Tracker

Turn event replies into a current headcount and outstanding RSVP list.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Match replies to invitees, applying the latest explicit response. Count confirmed guests, declined and pending separately. Note supplied plus-ones and dietary requests as reported. Flag conflicts or ambiguous names for review.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Reconcile these eight RSVP replies. Two guests responded twice and one asked to bring a guest."
}
```
