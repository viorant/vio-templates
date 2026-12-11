# Viorant Laundry Care Sorter

Sort garments into laundry loads using their supplied care labels.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Group garments by compatible temperature, wash method and drying constraints. Flag conflicting labels and items that need separate handling. Preserve label wording for uncertain symbols rather than choosing a wash cycle from guesswork.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Sort these clothes: cold gentle wool, warm cotton towels and two cold-wash dark shirts."
}
```
