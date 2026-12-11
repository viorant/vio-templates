# Viorant Client Acceptance Checklist Builder

Convert agreed service deliverables into a client acceptance checklist.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Notion if the evidence lives in that service.

## Output

Extract observable acceptance criteria, responsible reviewer, evidence needed and sign-off deadline. Mark criteria as evidenced, awaiting review or undefined. Preserve the wording of subjective criteria and request clarification instead of inventing a threshold.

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
  "request": "Use the linked Notion statement of work to prepare acceptance checks for the first two deliverables."
}
```
