# Viorant Course Prerequisite Path Checker

Check a proposed term schedule against supplied program prerequisite rules.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Google Drive if the evidence lives in that service.

## Output

Match completed and planned courses with formal prerequisites and co-requisites. Separate eligibility, sequencing conflicts and items requiring adviser confirmation. Preserve catalog year, term and any section-specific requirement in the output.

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
  "request": "Use the linked program catalog to check whether I can take Econometrics before completing Intro Statistics."
}
```
