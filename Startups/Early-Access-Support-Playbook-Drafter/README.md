# Viorant Early Access Support Playbook Drafter

Draft response and escalation rules for an early-access product cohort.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Translate known beta limitations and support coverage into response categories, ownership and escalation triggers. Include what agents can promise and what they need to verify. Return concise rules for a pilot support team, with uncovered scenarios marked.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Our beta is best effort. Urgent access issues go to the on-call lead, and billing questions go to the founder. Draft the playbook."
}
```
