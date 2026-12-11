# Viorant Technical Documentation Release Reviewer

Check a technical draft against source evidence and prepare a publish-readiness decision. The bundle uses CrewAI and Viorant Managed Mid, billed through Viorant credits. It uses the evidence supplied in the request and requires no external connectors.

## Workflows

- `review-outline` — Check that the draft identifies its audience, supported versions, prerequisites and expected outcomes. Identify missing setup, verification or recovery steps.
- `check-technical-claims` — Trace commands, flags, API examples and behavior claims to supplied source or test evidence. Classify discrepancies by impact and name the exact evidence needed for unverified examples.
- `prepare-release-decision` — Return a release status, blocking corrections, exact edits where supported and a concise verification checklist. Mark publication as pending human approval.

## Validate and deploy

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Send a required `request` string in the run input. Include the task and the relevant evidence or excerpts. Use the endpoint and run key supplied at deployment.

```json
{
  "request": "A tutorial documents --dry-run, while the supplied CLI help lists --preview. The only smoke test predates the release under review."
}
```

## Source and license

Viorant adaptation of the [upstream template](https://github.com/Maximilien-ai/templates/blob/88d604c056b11d270747b013ca49e603d4351324/templates/technical-writing/TEMPLATE.md). See [LICENSE.md](LICENSE.md) for both copyright notices.
