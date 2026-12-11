# Viorant Thesis Defense Practice Builder

Generate defense practice questions from the student’s supplied thesis summary.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Generate questions covering contribution, choice of method, assumptions, limitations and implications. Tie each to a claim in the summary. Provide a short note on what evidence a strong response would cite, without composing the student’s answers.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Generate eight practice questions using my thesis abstract and two stated methodological limitations."
}
```
