# Viorant Service Capacity Planner

Check whether booked work and new service jobs fit the owner’s capacity.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Normalize booked and proposed jobs to the same work units. Subtract unavailable time and the caller’s buffers before comparing demand with available capacity. Identify the first overloaded period and show feasible shifts using the supplied deadlines and dependencies.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "I have 24 delivery hours next week, 17 already booked, and need 3 hours of contingency. Can I fit two new jobs requiring 4 and 5 hours?"
}
```
