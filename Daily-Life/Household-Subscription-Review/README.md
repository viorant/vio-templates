# Viorant Household Subscription Review

Summarize subscription usage and upcoming renewals against the user’s priorities.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Normalize recurring prices to a shared period where frequency is clear. Report renewal dates, usage and dependencies from the supplied records. Flag review candidates using the user’s criteria and distinguish avoidable future costs from already-paid charges.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "I pay USD 12 monthly for a service I used once this quarter and USD 60 annually for one I use every week. Compare them and show equivalent monthly costs."
}
```
