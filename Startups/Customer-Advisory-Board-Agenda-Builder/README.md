# Viorant Customer Advisory Board Agenda Builder

Build a customer advisory session agenda around decisions and feedback goals.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Convert the supplied feedback objectives into timed discussion blocks. Reserve time for disagreement, keep prompts neutral and identify the one decision the team needs afterward. Include what can be shared and what to keep internal.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Plan a 60-minute advisory board session on notification defaults with three feedback goals."
}
```
