# Viorant Research Data Dictionary Reviewer

Check a research data dictionary for missing definitions and incompatible encodings.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Review variable names, types, units, allowed values, missingness codes and derivations. Compare the dictionary with supplied sample rows where available. Prioritize issues that make analysis or reuse ambiguous and identify the minimum correction for each.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Review a dictionary where age is numeric but 999 means missing and the unit field is blank."
}
```
