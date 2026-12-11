# Viorant Feature Flag Retirement Reviewer

Review evidence that a product feature flag is ready for retirement.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize GitHub if the evidence lives in that service.

## Output

For the named repository and flag, review supplied rollout status and references in code, tests and configuration. Separate the winning path from fallbacks and check for environment differences, temporary owners and rollback dependencies. Return a retire, wait or unverified judgment with evidence and a cleanup checklist for review.

## Connector setup

Use a GitHub account with read access to the named evidence. Configure the OAuth client requested by `vio connect` before staging authorization. Stage the account and confirm that it exposes the declared tools before deploying.

```bash
vio connect github
vio validate agent.vio --check-tools
```

Declared tools: `get_file_contents`, `search_code`.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Review flag new_dashboard in the named repository. The rollout is reported at 100 percent, but no rollback owner is listed."
}
```
