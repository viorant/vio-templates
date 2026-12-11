# Viorant Appointment No-Show Logger

Turn attendance records into a consistent no-show incident log.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Record appointment time, arrival window, contact attempts and observed outcome. Apply the supplied definitions to distinguish no-show, late arrival and cancellation. Preserve evidence timestamps and flag disputed events. Leave any fee or outreach to the provider.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "A visit was booked for 10:00 with a 15-minute grace period. No one arrived and a call was logged at 10:22. Record the event."
}
```
