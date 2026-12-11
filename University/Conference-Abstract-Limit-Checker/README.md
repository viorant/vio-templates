# Viorant Conference Abstract Limit Checker

Check a conference abstract against the submission’s format and word limits.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Use the organizer’s stated word-count inclusions and heading requirements. Count or estimate words transparently if formatting is ambiguous, identify missing sections and suggest targeted cuts while preserving the research claim and method.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The venue permits 250 words excluding title and requires Background, Methods, Results and Conclusion. Check this draft."
}
```
