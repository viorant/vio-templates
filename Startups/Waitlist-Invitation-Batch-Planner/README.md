# Viorant Waitlist Invitation Batch Planner

Prioritize an opt-in waitlist batch using cohort goals and capacity limits.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Apply documented eligibility and cohort constraints, preserve opt-outs, and deduplicate using supplied identifiers. Show batch size and selection criteria plus a reserve list. Mark missing eligibility rather than inferring sensitive characteristics.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Select a batch of 20 from this opt-in waitlist. Reserve five places for small design teams."
}
```
