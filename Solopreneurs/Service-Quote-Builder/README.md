# Viorant Service Quote Builder

Calculate an itemized service quote from a supplied rate card and job brief.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Map requested deliverables to rate-card items. Show quantity, unit, unit rate, line total, subtotal and any supplied discount or tax. Separate optional items and note the assumptions that affect the amount. Ask for missing rates, currency or tax inputs when required. Return a customer-ready draft and its arithmetic.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Quote 3 hours of setup at USD 90 per hour plus a USD 40 materials fee. A second visit at USD 120 is optional. No tax applies in this example."
}
```
