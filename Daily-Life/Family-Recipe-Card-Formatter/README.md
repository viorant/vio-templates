# Viorant Family Recipe Card Formatter

Convert informal recipe notes into a structured recipe card.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Preserve original quantities, order, times and temperatures. Build ingredient and method sections, note yields and mark missing measurements. Distinguish family notes from explicit instructions and avoid filling in steps that could change the result.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Format these handwritten pancake notes into a recipe card. The yield was never written down."
}
```
