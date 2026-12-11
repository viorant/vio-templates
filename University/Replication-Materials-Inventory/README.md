# Viorant Replication Materials Inventory

Inventory the files and instructions a reader would need to reproduce a published analysis.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Check supplied manifests for datasets or access notes, executable entry points, dependency versions, run order and expected outputs. Mark clearly what exists versus what must be requested. Do not claim replication was run based on an inventory alone.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The repository provides code and an output table but no data access notes or lockfile. Build the replication inventory."
}
```
