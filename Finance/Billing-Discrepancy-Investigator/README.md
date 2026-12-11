# Billing Discrepancy Investigator

Compare billed amounts with contract terms and isolate the cause of discrepancies.

## Workflows

- **`billing-review`** — Match the agreement and invoice by customer, period, currency and line item. Recalculate the expected amounts for documented quantities, rates and credits. Show expected versus billed, supporting references and the question for the billing owner. Use Stripe only to retrieve the referenced invoice and its line items.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Notion** — `billing-review`.
- **Stripe** — `billing-review`.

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
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the billing-review workflow. Include your task details and source material here."}'
```
