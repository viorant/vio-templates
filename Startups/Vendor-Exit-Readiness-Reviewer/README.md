# Viorant Vendor Exit Readiness Reviewer

Identify gaps in a startup’s ability to migrate away from a vendor.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Inventory export formats, retention windows, dependencies and migration owners from the supplied records. Distinguish documented export paths from assumptions and list evidence needed to test data portability. Rank blockers by how they affect a planned exit.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Our vendor exports CSV but attachments use private URLs. Assess the exit checklist using the supplied materials."
}
```
