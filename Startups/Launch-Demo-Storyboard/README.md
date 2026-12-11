# Viorant Launch Demo Storyboard

Turn a product workflow into a short launch-demo storyboard.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Select one audience, one before-and-after outcome and one supported product workflow. Write a timed sequence with screen actions, voiceover, captions and one call to action. Identify shots or claims that require proof. Keep the plan within the requested runtime.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "For a 45-second demo, show how a team reviews an approval request and exports its decision log."
}
```

The workflow is inspired by oStack and adapted for review in Viorant.
