# Viorant Pricing Page Plan Matrix Auditor

Check that plan entitlements are accurately represented on a pricing page.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Notion if the evidence lives in that service.

## Output

Compare each public plan row with the approved entitlement matrix. Flag inconsistent quotas, qualifiers, billing cadence or feature names, and propose narrowly scoped corrections. Preserve ambiguous pricing policy for human review.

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
  "request": "The public page says unlimited exports, but the linked approved matrix says 50 per month on Starter. Review the discrepancy."
}
```
