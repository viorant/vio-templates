# Viorant Assignment Requirements Trace Checker

Map a student’s draft to the deliverables and constraints in an assignment brief.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Extract required deliverables, format, scope and submission constraints. Mark each evidenced, missing or unclear based on the draft. Cite the brief and existing draft sections. Return a concise checklist the student can act on.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "My assignment requires a 750-word analysis, two primary sources and an annotated appendix. Check the provided draft outline."
}
```
