# Viorant Build or Buy Criteria Mapper

Compare build and buy options against a startup’s stated decision criteria.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

List the criteria, weights and explicit constraints approved by the caller. Compare each option using sourced costs, implementation effort, ownership and lock-in over the same horizon. Flag missing evidence and identify which assumption could change the ranking.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Compare an internal queue and a managed queue for a six-month pilot using the supplied estimates and maintenance limits."
}
```
