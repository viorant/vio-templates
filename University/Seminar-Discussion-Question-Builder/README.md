# Viorant Seminar Discussion Question Builder

Draft discussion questions grounded in assigned readings.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Notion if the evidence lives in that service.

## Output

Identify the readings’ central claims and one substantive tension or unresolved question. Write open-ended prompts that cite passages and progress from interpretation to critique and comparison. Give the facilitator one brief follow-up per prompt.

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
  "request": "Use the two linked reading notes to prepare four questions for a 40-minute seminar."
}
```
