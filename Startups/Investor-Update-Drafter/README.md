# Viorant Investor Update Drafter

Turn verified startup metrics and milestones into a concise investor update.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Notion if the evidence lives in that service.

## Output

Organize the supplied period into highlights, metrics, challenges, priorities and specific asks. Retain definitions, dates, baselines and denominators. Flag stale or conflicting figures and preserve confidentiality labels. Use the supplied facts without implying a financing commitment or forecasting returns.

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
  "request": "Draft the May update using the linked Notion metrics page and this ask: introductions to two design partners in logistics."
}
```
