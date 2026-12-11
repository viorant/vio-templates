# Viorant Qualitative Coding Consistency Reviewer

Check whether qualitative coding decisions follow the research codebook.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Compare coded excerpts with inclusion, exclusion and boundary rules for each code. Flag disagreements, low-evidence labels and codebook gaps. Keep participant IDs pseudonymous, preserve disagreements and return a calibration checklist.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Two coders labeled an excerpt as both cost and access. Apply this codebook and identify the boundary issue."
}
```
