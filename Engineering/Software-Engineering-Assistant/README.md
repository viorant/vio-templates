# Software Engineering Assistant

Prepare engineering plans, reviews, incident summaries and technical documentation.

## Workflows

- **`architecture`** — Describe requirements, interfaces and alternatives. Record the decision, trade-offs and conditions for revisiting it.
- **`code-review`** — Inspect the supplied diff for regressions and defensive fixes. Give file and line evidence, severity and focused tests.
- **`debug`** — Order hypotheses from supplied symptoms and logs. Recommend safe diagnostic checks and fixes, and mark unverified causes.
- **`deploy-checklist`** — Create preflight, rollout and recovery checkpoints. Identify owners, verification signals, approval dependencies and rollback triggers.
- **`documentation`** — Write for the intended reader. Describe prerequisites, usage, examples and failure behavior using the provided implementation details.
- **`incident-response`** — Summarize impact and timeline, prioritize containment and recovery, and draft a post-incident review with verifiable follow-up actions.
- **`standup`** — Group changes into completed work, next steps and blockers. Retain important issue references and decisions.
- **`system-design`** — Translate requirements into components, data flows and contracts. Address capacity, failure handling and operational trade-offs.
- **`tech-debt`** — Group maintenance problems by root cause. Estimate impact and effort, and propose a staged remediation order.
- **`testing-strategy`** — Map requirements and risks to unit, integration or end-to-end coverage. Include boundary cases and test data needs.

## Connectors

These read connections provide additional evidence for the listed workflows.

- **Atlassian Rovo** — `standup`, `debug`, `tech-debt`, `incident-response`.
- **GitHub** — `code-review`, `deploy-checklist`, `standup`, `architecture`, `debug`, `documentation`, `system-design`, `tech-debt`, `testing-strategy`. Supply your OAuth app credentials when prompted.
- **PostHog** — `debug`, `incident-response`.

## Deploy and run

Sign in with `vio login`. From this folder, initialize the Space, authorize the listed connectors and deploy:

```bash
vio init
vio connect atlassian-rovo
vio connect github
vio connect posthog
vio validate agent.vio --check-tools
vio deploy agent.vio --target viorant_cloud
```

The bundle uses Viorant Managed Mid and runs on Viorant credits. Leave the provider credentials unset. Use the authorized account and supply the project, document or record identifiers in your request. You can also include source material directly.

Set `request` to the task and include the relevant source material. To select a workflow explicitly, include its name in the request. Replace the sample input below and set `DEPLOYMENT_ID` to the ID returned by deploy.

```bash
vio run "$DEPLOYMENT_ID" --input '{"request": "Use the architecture workflow. Include your task details and source material here."}'
```
