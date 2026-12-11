# Viorant Inbox and Calendar Triage Desk

Triage supplied inbox threads and calendar entries into drafts, scheduling options and follow-ups. The bundle uses CrewAI and Viorant Managed Mid, billed through Viorant credits. It uses the evidence supplied in the request and requires no external connectors.

## Workflows

- `triage-inbox` — Group threads into urgent, reply, delegate or defer based on due dates, stated priorities and blockers. Include thread IDs and draft replies only when there is enough context.
- `review-calendar` — Normalize timezones and include travel, preparation and focus blocks. Identify hard and soft conflicts and suggest alternatives within supplied availability. Mark options that require attendee confirmation.
- `route-follow-ups` — Return a short action list with the documented owner, deadline and source for each item. Distinguish confirmed commitments from proposed next steps.

## Validate and deploy

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Send a required `request` string in the run input. Include the task and the relevant evidence or excerpts. Use the endpoint and run key supplied at deployment.

```json
{
  "request": "A supplier needs a reply by noon. A budget review ends at 14:00 and an off-site meeting starts at 14:15 with a 30-minute commute. Draft a plan."
}
```

## Source and license

Viorant adaptation of the [upstream template](https://github.com/Maximilien-ai/templates/blob/88d604c056b11d270747b013ca49e603d4351324/templates/email-calendar-manager/TEMPLATE.md). See [LICENSE.md](LICENSE.md) for both copyright notices.
