# Viorant Research Poster Layout Planner

Organize supplied research content into a poster layout for the available space.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Order the poster around the research question, key result and strongest supporting figure. Allocate limited space and set a reading order. Suggest shorter captions and note where results or credits are missing. Keep all scientific claims tied to supplied evidence.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Plan an A0 poster for one research question, three figures and a short limitations section."
}
```
