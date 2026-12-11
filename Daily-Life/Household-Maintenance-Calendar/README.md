# Viorant Household Maintenance Calendar

Turn appliance and household maintenance intervals into a dated checklist.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Use supplied manuals or service records to identify maintenance tasks, intervals and the most recent completion date. Calculate next due dates from those inputs, flag missing dates and separate tasks explicitly assigned to professionals. Return a chronological checklist.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The air filter was changed on March 5 and the manual says to replace it every 90 days. Build a checklist as of April 1."
}
```
