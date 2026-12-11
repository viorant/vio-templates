# Viorant House Guest Welcome Note

Draft a home welcome note for guests using the host’s supplied instructions.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Organize arrival, parking, access arrangements, shared spaces and departure steps. Put time-sensitive information first and identify details the host needs to fill. Keep access credentials out of the draft unless the host explicitly supplies them for inclusion.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Draft a short welcome note: check-in after 16:00, park in visitor bay 2, and leave the key in the agreed place."
}
```
