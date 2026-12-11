# Viorant Household Inventory Indexer

Organize possessions into a searchable room-by-room household inventory.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Notion if the evidence lives in that service.

## Output

Record item, room, condition, purchase date and evidence link where supplied. Merge duplicate entries only when identifiers support a match. Flag unclear locations or identifying details and produce a compact inventory without guessing value.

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
  "request": "Organize the items on my linked household Notion page into a room-by-room inventory."
}
```
