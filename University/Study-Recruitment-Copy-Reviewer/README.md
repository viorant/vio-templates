# Viorant Study Recruitment Copy Reviewer

Check participant recruitment copy against supplied institutional approval conditions.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Compare the draft with approved eligibility, compensation, contact information, burden and consent language. Flag deviations as items for the research team or institution to review. Keep claims neutral and avoid inferring approval that is not documented.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The approval says a 20-minute session and USD 15 compensation. The draft says 10 minutes and USD 20. Review the copy."
}
```
