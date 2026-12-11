# Viorant Office Hours Question Preparer

Turn a student’s attempted work into a concise office-hours question list.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Extract what the student tried, where the attempt breaks and the specific concept requiring clarification. Write concise questions with references to the problem or reading and order by importance. Keep the student’s original attempt intact.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "I tried substitution on problem 4 and got two incompatible equations. Help me ask about the step that fails."
}
```
