# Viorant Service Inquiry Fit Screener

Screen a new inquiry against the provider’s services, minimum job size and exclusions.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Compare each requested outcome with the supplied service menu, client prerequisites, budget floor and exclusions. Return fit, clarify or refer with the controlling criterion and up to three qualification questions. Preserve the distinction between the stated budget and a proposed quote.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "We offer on-site setup for teams of up to 10. A client asks for remote setup for 25 people. Check fit and suggest a question."
}
```
