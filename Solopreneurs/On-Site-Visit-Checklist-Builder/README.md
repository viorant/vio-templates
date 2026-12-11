# Viorant On-Site Visit Checklist Builder

Build a practical readiness checklist for a service visit at a client site.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Extract access windows, on-site contacts, parking, required supplies and client prerequisites. Separate tasks to complete before departure from tasks to confirm at arrival. Flag contradictions or missing access details before the visit.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The visit starts at 09:00, loading is on the east side and a site contact must meet us at reception. Build the checklist."
}
```
