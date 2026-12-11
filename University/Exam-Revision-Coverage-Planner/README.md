# Viorant Exam Revision Coverage Planner

Build an exam revision plan around syllabus topics and confidence gaps.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Use the exam date, syllabus weight, current confidence and available study windows to allocate practice. Include reviews of weak topics and retrieval sessions. Preserve any topic weights the instructor gave and mark unknown weight separately.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "I have six hours before my exam. Probability is 40 percent of the exam and my weakest area. Plan revision."
}
```
