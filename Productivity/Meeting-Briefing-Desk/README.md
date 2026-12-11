# Viorant Meeting Briefing Desk

Build a short pre-meeting brief from the agenda, attendee roles and previous decisions. The bundle uses CrewAI and Viorant Managed Mid, billed through Viorant credits. It uses the evidence supplied in the request and requires no external connectors.

## Workflows

- `review-context` — Extract the meeting purpose, attendee roles, prior commitments and open decisions from the supplied sources. Keep inferred priorities clearly labeled.
- `assemble-brief` — Draft a timed agenda with the decision first when appropriate. Include concise talking points, decision questions and likely objections grounded in the briefing material.
- `check-readiness` — Return a one-screen brief with the most important outcome, any unresolved information, and a clear close that confirms decisions, owners and timing.

## Validate and deploy

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Send a required `request` string in the run input. Include the task and the relevant evidence or excerpts. Use the endpoint and run key supplied at deployment.

```json
{
  "request": "Prepare for a 25-minute renewal meeting. The account owner wants a decision on scope. The previous notes record an unresolved reporting requirement."
}
```

## Source and license

Viorant adaptation of the [upstream template](https://github.com/Maximilien-ai/templates/blob/88d604c056b11d270747b013ca49e603d4351324/templates/meeting-prep-desk/TEMPLATE.md). See [LICENSE.md](LICENSE.md) for both copyright notices.
