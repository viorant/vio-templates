# Viorant Library Loans Organizer

Organize library loans by due date, renewability and return location.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Extract item, branch, due date, renewal status and hold restrictions. Group items that can be returned together. Flag due dates without a year or timezone where that matters, and provide a prioritized reminder list without renewing any loans.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Two books are due Monday at Central Library and one is due Tuesday at West Branch. The Monday cookbook has a hold."
}
```
