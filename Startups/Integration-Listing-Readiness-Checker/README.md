# Viorant Integration Listing Readiness Checker

Check an integration marketplace listing against its submission requirements.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Map each marketplace requirement to the proposed integration listing, assets and support information. Check scope claims, supported versions and required screenshots. Return a submission checklist with blockers and evidence references.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Review the marketplace draft against the platform checklist. The support URL and one required screenshot are missing."
}
```
