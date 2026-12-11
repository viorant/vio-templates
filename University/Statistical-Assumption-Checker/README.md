# Viorant Statistical Assumption Checker

Review whether a proposed statistical method fits the study design and supplied data.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Identify the outcome scale, sampling unit, dependence, missingness and analysis goal. Map those conditions to the proposed method. Separate assumptions supported by the supplied evidence from diagnostics still needed. Suggest a method alternative only when the design motivates it.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "I plan an independent-samples t-test on pre/post scores from the same 24 students. Review the design and assumptions."
}
```
