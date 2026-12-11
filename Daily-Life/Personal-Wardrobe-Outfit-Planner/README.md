# Viorant Personal Wardrobe Outfit Planner

Build outfits for specified occasions using items already owned.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Group available items into complete outfits based on dress code, supplied weather and comfort preferences. Reuse staples where useful and flag a missing layer only when necessary. Return one backup option if the event conditions change.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Build two outfits for a casual outdoor weekend using dark jeans, trainers, a light sweater, a rain jacket and a black shirt."
}
```
