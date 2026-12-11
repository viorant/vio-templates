# Viorant Lab Report Rubric Mapper

Map a student’s existing lab report sections to course rubric requirements.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Quote rubric criteria and map them to supplied section headings or excerpts. Mark evidence present, partial or missing and suggest what the student should add. Focus on structure, interpretation and source traceability without inventing observations or doing the experiment.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The rubric requires an uncertainty section and a labeled figure. Review the submitted draft’s section list."
}
```
