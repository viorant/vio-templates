# Viorant Research Paper Validator

Audit whether a manuscript’s claims, methods and reported results are supported by its evidence.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request. Authorize Google Drive if the evidence lives in that service.

## Output

Trace major claims to figures, tables or cited source excerpts. Compare the stated design, sample and analysis with what the results support. Flag mismatched numbers, missing evidence, overclaiming and limits to reproducibility. Return a severity-ranked review with page or section references. Treat outside citations as unverified unless supporting material was supplied.

## Connector setup

Use a Google Drive account with read access to the named evidence. Configure the OAuth client requested by `vio connect` before staging authorization. Stage the account and confirm that it exposes the declared tools before deploying.

```bash
vio connect google-drive
vio validate agent.vio --check-tools
```

Declared tools: `read_file_content`.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Review manuscript Drive file ID FILE123. Check whether the abstract’s causal claim is supported by the observational methods and Table 2."
}
```
