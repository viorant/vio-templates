# Viorant Service Referral Partner Matcher

Compare an out-of-scope inquiry with a supplied partner directory.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Use the stated specialty, geography, turnaround and constraints to filter the approved partners. Return up to three matches with the supporting directory details and any availability gaps. Ask before proposing a match when essential criteria are missing.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Match this out-of-area signage request against the three approved partners and their service zones below."
}
```
