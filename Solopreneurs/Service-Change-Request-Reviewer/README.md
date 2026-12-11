# Viorant Service Change Request Reviewer

Compare a client change request with the agreed scope and draft a change note.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Notion if the evidence lives in that service.

## Output

Compare each request with the approved deliverables, acceptance terms and exclusions. Mark included, out of scope or unclear, with a source reference. State likely timing and cost impacts only where the supplied rates or dependencies support them. Draft the proposed change and the decision needed before work starts.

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
  "request": "The client now wants subtitles in a second language. Compare the request with the approved scope on the Notion page I linked."
}
```
