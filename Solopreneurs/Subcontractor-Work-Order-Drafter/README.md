# Viorant Subcontractor Work Order Drafter

Prepare a subcontractor work order from an approved job brief.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Extract assigned tasks, exclusions, dependencies, location, provided materials and completion evidence. Keep approvals and client communication with the roles named by the caller. Return a draft work order and unresolved fields before it can be shared.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The photographer gets two hours on site and supplies 10 edited images; the studio handles all client communication. Draft the work order."
}
```
