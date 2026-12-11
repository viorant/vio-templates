# Viorant Peer Review Response Matrix

Map reviewer comments to revisions, evidence and unresolved responses.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Notion if the evidence lives in that service.

## Output

Create a row for each distinct reviewer concern, with reviewer ID, proposed reply, exact revision location and status. Distinguish changes already made from proposals. Keep disagreement respectful and attach supporting evidence where supplied.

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
  "request": "Use the linked reviewer-comment page and draft notes to map each methods concern to a response."
}
```
