# Viorant Service Warranty Intake Organizer

Collect the facts needed to hand off a service warranty claim.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Extract original job ID, service date, reported issue, evidence and requested remedy. Compare supplied warranty intake requirements and return missing documents. Keep reported facts separate from observations and leave eligibility decisions to the designated reviewer.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "A client reports a fault 18 days after a repair and attached photos but no invoice. Organize the intake."
}
```
