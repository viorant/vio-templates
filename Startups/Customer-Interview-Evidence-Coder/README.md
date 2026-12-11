# Viorant Customer Interview Evidence Coder

Code customer interview excerpts into traceable evidence about needs and workarounds.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Notion if the evidence lives in that service.

## Output

Assign open codes to short excerpts, then group them into problems, triggers, workarounds and objections. Count participants rather than excerpts and distinguish customer statements from interpretation. Include source identifiers, disagreement and gaps that shape the next interview.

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
  "request": "Code the excerpts on the two linked Notion interview pages. Compare how operations leads respond when monthly close runs late."
}
```
