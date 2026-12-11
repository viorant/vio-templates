# Viorant Beta Exit Readiness Scorecard

Assess a product beta against its agreed exit criteria.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Notion if the evidence lives in that service.

## Output

Map each exit criterion to supplied beta evidence and mark it passed, failed or unverified. Check cohort coverage, unresolved failures and any exceptions. State which decisions are ready and which need additional evidence.

## Connector setup

Use a Notion account with read access to the named evidence. Stage the account and confirm that it exposes the declared tools before deploying.

```bash
vio connect notion
vio validate agent.vio --check-tools
```

Declared tools: `notion-fetch`.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Evaluate the linked beta scorecard. Adoption met the threshold, but recovery testing has no recorded outcome."
}
```
