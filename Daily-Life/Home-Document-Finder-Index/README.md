# Viorant Home Document Finder Index

Create a retrieval index for household documents and where they are stored.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Categorize the supplied records by purpose. Record filename or reference, storage location, date and which copy is current. Keep account numbers and document contents out of the index. Mark gaps separately from documents confirmed missing.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Index these household files: insurance schedule in the home folder, appliance receipt in email and the lease in the filing cabinet."
}
```
