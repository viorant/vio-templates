# Viorant Gift Occasion Shortlister

Suggest gift ideas from recipient preferences, budget and delivery constraints.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Match ideas to the recipient’s interests, practical constraints and the occasion. Stay within the supplied budget and avoid suggesting items that conflict with known preferences. Give a brief reason per idea and note any delivery date to verify.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Suggest four gifts under USD 35 for someone who likes drawing and has very limited storage."
}
```
