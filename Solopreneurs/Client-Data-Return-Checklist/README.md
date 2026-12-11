# Viorant Client Data Return Checklist

Prepare a checklist for returning client files at the end of a service engagement.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Notion if the evidence lives in that service.

## Output

Inventory deliverables and return commitments from the supplied record. Record the owner, destination, access status and delivery evidence for each item. Mark any records subject to retention as requiring review. Produce a handoff checklist without transferring or deleting data.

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
  "request": "Use the linked closeout page to list which working files must be handed over and which still need approval."
}
```
