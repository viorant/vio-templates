# Viorant Thesis Milestone Mapper

Build a thesis timeline from program requirements and supervisor checkpoints.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Work backward from the submission date and program deadlines. Map dependencies between approvals, research activities, drafting, feedback and final checks. Preserve supervisor turnaround estimates and add requested buffer. Identify the earliest date that risks the final deadline.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The thesis is due May 30. My supervisor needs 14 calendar days for feedback and I need seven days to revise. Map the latest workable draft dates."
}
```
