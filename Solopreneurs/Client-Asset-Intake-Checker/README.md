# Viorant Client Asset Intake Checker

Check that a service client supplied the files and approvals required to start.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Google Drive if the evidence lives in that service.

## Output

Compare the named deliverables against the supplied intake checklist. Check format, version and approval only when evidenced. Mark items received, incomplete or missing. Return a short request listing only what the client still needs to provide.

## Connector setup

Use a Google Drive account with read access to the named evidence. Configure the OAuth client requested by `vio connect` before staging authorization. Stage the account and confirm that it exposes the declared tools before deploying.

```bash
vio connect google-drive
vio validate agent.vio --check-tools
```

Declared tools: `read_file_content`.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Check Drive file ID FILE123 against this intake checklist: final SVG logo, approved headline and one 1200 px landscape image."
}
```
