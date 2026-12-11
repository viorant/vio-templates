# Viorant Product Claim Evidence Checker

Check product-launch claims against the evidence supplied for each claim.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Extract discrete measurable claims and map each to a demo, benchmark, documented feature or approval. Flag unsupported comparatives and ambiguous measurement conditions. Propose wording limited to what the evidence shows.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The copy says twice as fast. The benchmark covers one scenario and one team. Suggest evidence-backed wording."
}
```
