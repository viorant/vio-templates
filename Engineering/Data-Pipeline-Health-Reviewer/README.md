# Viorant Data Pipeline Health Reviewer

Review pipeline run evidence for freshness, quality failures and downstream impact. The bundle uses CrewAI and Viorant Managed Mid, billed through Viorant credits. It uses the evidence supplied in the request and requires no external connectors.

## Workflows

- `review-run-health` — Use the supplied as-of time and timezone. Compare job status and last successful output with expected frequency and freshness targets. Identify affected tables and consumers from the dependency map.
- `check-quality` — Compare observed row counts, null rates, duplicate keys and referential checks with supplied baselines. Report the check window, value, threshold and source for each failure. Mark missing checks as unverified.
- `prepare-triage` — Prioritize failures by supported impact. Distinguish symptoms from candidate causes, state the next read-only diagnostic check and leave reruns or schema changes for approval.

## Validate and deploy

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Send a required `request` string in the run input. Include the task and the relevant evidence or excerpts. Use the endpoint and run key supplied at deployment.

```json
{
  "request": "Review an hourly orders pipeline whose last successful run was three hours ago. The SLA is 90 minutes and the daily dashboard depends on the orders table."
}
```

## Source and license

Viorant adaptation of the [upstream template](https://github.com/Maximilien-ai/templates/blob/88d604c056b11d270747b013ca49e603d4351324/templates/data-team/TEMPLATE.md). See [LICENSE.md](LICENSE.md) for both copyright notices.
