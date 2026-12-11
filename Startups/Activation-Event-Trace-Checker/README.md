# Viorant Activation Event Trace Checker

Trace one onboarding journey against expected event order and known prerequisites.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Compare one supplied event trace with the expected order. Identify missing, duplicated and out-of-order events and distinguish instrumentation gaps from observed user behavior. Preserve event timestamps, session boundaries and uncertainty.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The expected steps are sign-up, project creation, first invite. This trace contains sign-up followed by two identical invite events."
}
```
