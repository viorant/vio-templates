# Viorant Service Area Eligibility Checker

Determine whether a job location falls inside the provider’s coverage rules.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Match supplied postal codes or zones against the service area, exclusions and distance bands. Report covered, surcharge applies, outside or unknown. Ask for a postal code or an authoritative distance when necessary. Apply only the travel charges specified in the rules.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Our standard area includes 10001 and 10002. Zone 10003 carries a USD 30 travel fee. Check a job in 10003."
}
```
