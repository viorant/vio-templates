# Viorant Conference Operations Desk

Prepare a conference readiness review across tracks, speakers, venue capacity and sponsor commitments. The bundle uses CrewAI and Viorant Managed Mid, billed through Viorant credits. It uses the evidence supplied in the request and requires no external connectors.

## Workflows

- `review-program` — Map the agenda to rooms, speakers and handovers. Flag timing clashes and missing speaker confirmations, materials or accessibility details.
- `review-readiness` — Compare peak expected attendance with supplied room and staffing limits. List intake bottlenecks, overflow options, sponsor deliverables and approvals. Mark safety or venue limits that require organizer confirmation.
- `plan-follow-up` — For a completed conference, group feedback and unresolved commitments by audience. Assign only documented owners. For an upcoming event, return top blockers and a time-ordered review checklist.

## Validate and deploy

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Send a required `request` string in the run input. Include the task and the relevant evidence or excerpts. Use the endpoint and run key supplied at deployment.

```json
{
  "request": "Review a 180-person conference with two 90-seat rooms, 120 people registered for the same keynote, one unconfirmed speaker and a sponsor asset due Friday."
}
```

## Source and license

Viorant adaptation of the [upstream template](https://github.com/Maximilien-ai/templates/blob/88d604c056b11d270747b013ca49e603d4351324/templates/conference-ops-hub/TEMPLATE.md). See [LICENSE.md](LICENSE.md) for both copyright notices.
