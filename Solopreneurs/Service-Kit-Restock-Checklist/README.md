# Viorant Service Kit Restock Checklist

Turn counts and reorder thresholds into a restock list for upcoming service jobs.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Compare on-hand stock after reserved quantities with the reorder threshold and expected usage. Include unit, shortfall, pack-size adjustment and priority. Use only supplied supplier lead times and minimum order rules. Return quantities for review.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "We have 16 wipes, 12 are reserved and the minimum available stock is 10. Packs contain 8. Calculate the restock quantity."
}
```
