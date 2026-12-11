# Viorant Pantry Meal Planner

Plan meals around ingredients already on hand and the time available.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Prioritize items the user wants to use soon, apply supplied allergies and preferences, and propose simple meals for the available time. Consolidate missing ingredients into a short grocery list. Treat uncertain ingredient labels and storage information as gaps.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Make two vegetarian dinners using chickpeas, spinach and rice, each under 30 minutes. I am allergic to peanuts."
}
```
