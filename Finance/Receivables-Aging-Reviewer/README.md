# Receivables Aging Reviewer

Build an as-of receivables aging table and prioritize overdue accounts for review.

## Workflows

- **`aging-review`** — Use the supplied ledger export or authorized invoice reads to group open balances by days past due and currency. Account for credit notes and partial payments where provided. Reconcile totals to the source and label partial pagination or an unreconstructable historical balance before prioritizing accounts.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Stripe** — `aging-review`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect stripe
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the aging-review workflow. Include your task details and source material here."}'
```
