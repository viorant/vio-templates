# Viorant Literature Screening Assistant

Screen titles and abstracts against a supplied review protocol.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Apply each inclusion and exclusion criterion consistently. Return include, exclude or uncertain with one reason and the relevant excerpt. Deduplicate only when identifiers or matching bibliographic details support it. Keep full-text decisions pending when the abstract is inconclusive.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Include peer-reviewed studies on university commuter travel published after 2020. Screen the three abstracts below."
}
```
