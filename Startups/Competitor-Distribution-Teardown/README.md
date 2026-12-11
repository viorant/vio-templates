# Viorant Competitor Distribution Teardown

Assess a competitor’s acquisition tactics from supplied public evidence.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Group dated evidence by channel, audience, offer and conversion path. Distinguish directly observable activity from hypotheses about results. Rank plausible tactics to test based on fit and effort, and give each experiment a success metric. Do not estimate private traffic or revenue without evidence.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Use these public examples: two integration launch posts, a partner directory listing and a template library. Identify one channel hypothesis to test."
}
```

The workflow is inspired by oStack and adapted for review in Viorant.
