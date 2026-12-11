# Viorant Service Cancellation Terms Summarizer

Explain the provider’s supplied cancellation and rescheduling terms for one appointment.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Apply only the supplied policy, appointment time and notice timestamp. Show the notice interval, policy passage and stated consequence. Flag time-zone, business-day and policy-version ambiguity. Draft a neutral explanation without imposing any fee.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The booking starts at 15:00 Friday and the customer notified us at 11:00 Thursday. Our policy says 24 hours’ notice is required."
}
```
