# Viorant Search Visibility Change Triage

Explain changes in organic search visibility using supplied period reports.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Compare equivalent date windows and segment by query, page, device or country where available. Separate position, impressions and click-through changes. Check whether seasonality, tracking changes or page changes plausibly contribute, and give a small ordered list of next checks. Do not assert causation from timing alone.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Compare these two Search Console exports. Branded clicks are flat; nonbranded mobile impressions fell 20 percent while average position stayed unchanged."
}
```

The workflow is inspired by oStack and adapted for review in Viorant.
