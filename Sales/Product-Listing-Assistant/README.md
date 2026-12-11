# Product Listing Assistant

Write product listings and review them against supplied marketplace requirements.

## Workflows

- **`listing-audit`** — Compare a listing with the supplied requirements and product facts. Rank missing attributes, unsupported claims and discoverability issues.
- **`product-listing`** — Draft a title, structured attributes, benefit bullets and a description. Follow supplied limits and avoid inventing product features.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Stripe** — `listing-audit`, `product-listing`.
- **Tavily** — `listing-audit`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect stripe
vio connect tavily
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the listing-audit workflow. Include your task details and source material here."}'
```
