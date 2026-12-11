# Viorant Return Window Organizer

Extract return deadlines and required steps from purchase and policy records.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Use the applicable purchase or delivery date and the policy’s stated counting rule. Record the deadline, exclusions, proof required and return method for each item. Flag ambiguous policies without inventing a date. Sort upcoming deadlines first and cite policy excerpts.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Item A was delivered April 2. Its policy allows 30 days starting the next day. Item B is marked final sale."
}
```
