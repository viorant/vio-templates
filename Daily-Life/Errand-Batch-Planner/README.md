# Viorant Errand Batch Planner

Group errands into a practical sequence using supplied locations and opening hours.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Group stops by neighborhood and order them around deadlines, opening hours and dependencies. Use supplied travel estimates and leave a buffer where timing is uncertain. Return a sequence, what to bring and any stop likely to be infeasible.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The library closes at 16:00. The parcel drop-off and pharmacy are next door. I have 75 minutes starting at 15:00."
}
```
