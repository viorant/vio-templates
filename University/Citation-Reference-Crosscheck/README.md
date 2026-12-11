# Viorant Citation Reference Crosscheck

Reconcile in-text citation keys with bibliography entries in a supplied manuscript.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Match each in-text citation to a unique list entry. Flag missing, orphaned and ambiguous entries with locations, and mark style consistency separately. Preserve citations as supplied and avoid inventing bibliographic details.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Crosscheck Lee 2022 and Gomez 2020 in this excerpt against the supplied bibliography, which only lists Lee 2022."
}
```
