# Viorant Proposal Follow-up Drafter

Draft one follow-up for a pending service proposal using the contact history.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Check the proposal date, latest reply, next agreed contact date and any opt-out or bounce. When a follow-up is appropriate, draft one short message with a specific reason to reply and a single low-friction next step. When contact should be paused, give the reason. Stay within the supplied offer and avoid inventing urgency.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "I sent a website maintenance proposal on May 3. They asked me to check back May 10. It is May 10 and there has been no reply."
}
```

The workflow is inspired by oStack and adapted for review in Viorant.
