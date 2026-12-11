# Viorant Weekend Reading Selector

Pick a personal reading shortlist from an existing queue and available time.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Use page counts or stated reading-time estimates, interests and mood to choose a short sequence. Separate started books from optional additions and flag uncertain durations. Give one swap if the user has less time than planned.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "I have 90 minutes this weekend. Choose from my 80-page novella, a 12-page article and a 25-page essay."
}
```
