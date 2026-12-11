# Accounting Workflow Assistant

Prepare accounting drafts and check financial records for discrepancies.

## Workflows

- **`audit-support`** — Build an evidence index mapped to audit requests. Identify missing support and produce a status list for reviewer follow-up.
- **`close-management`** — List close tasks in dependency order with owners, deadlines and blockers. Flag items that threaten the reporting date.
- **`financial-statements`** — Map supplied balances to statement lines and check that totals reconcile. Explain material movements with sources and assumptions.
- **`journal-entry-prep`** — Show proposed account, amount, period and rationale for each line. Confirm that debits equal credits and list required support.
- **`journal-entry`** — Draft an adjusting entry and calculate any reversal schedule. Explain assumptions, currency and where the amounts came from.
- **`reconciliation`** — Match transactions across the supplied records. Separate timing differences and errors and show the residual balance.
- **`sox-testing`** — Record the control objective, population, sampling basis and evidence. Describe exceptions and route conclusions for review.
- **`variance-analysis`** — Compare actuals with the supplied baseline. Quantify absolute and relative changes and label unverified drivers.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `audit-support`, `close-management`, `financial-statements`, `journal-entry`, `journal-entry-prep`, `reconciliation`, `sox-testing`, `variance-analysis`.
- **Stripe** — `reconciliation`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect notion
vio connect stripe
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the audit-support workflow. Include your task details and source material here."}'
```
