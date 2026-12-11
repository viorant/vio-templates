# Viorant Moving Box Label Planner

Plan numbered moving-box labels and a matching unpacking index.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Group items by destination room and unpacking priority. Assign box numbers, contents summaries and a first-night marker where appropriate. Keep labels short and preserve fragile or keep-upright notes supplied by the user.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Moving from a studio to a one-bedroom. Assign labels for kitchen, desk, bathroom supplies and first-night essentials."
}
```
