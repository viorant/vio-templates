# Viorant Design Partner Fit Scorer

Score nominated design partners against a pilot’s participation requirements.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Apply the supplied rubric to nominated accounts using explicit evidence for problem fit, commitment and representation. Preserve unknowns and report them separately from low scores. Return a ranked shortlist with one validation question per unresolved criterion.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Score the two nominated accounts against weekly feedback, data access and early workflow fit using this rubric."
}
```
