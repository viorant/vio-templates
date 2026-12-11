# Viorant Service Package Cost Worksheet

Calculate the direct cost and contribution of a standard service package.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Multiply labor and material quantities by the supplied cost rates. Allocate fixed costs only under the user’s stated rule. Show contribution amount and percentage with the selling price and units. Surface omitted costs and return a worksheet with traceable calculations.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "A USD 450 package uses 4 hours at USD 60 per hour and USD 40 in materials. Calculate direct cost and contribution."
}
```
