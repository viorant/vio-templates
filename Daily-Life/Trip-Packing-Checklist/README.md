# Viorant Trip Packing Checklist

Create a packing checklist for the itinerary, activities and luggage limits supplied.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Group items by use and bag. Calculate quantities using trip length, laundry access and planned activities. Note constraints such as the luggage limit provided by the caller and identify anything to confirm before departure. Keep choices practical and avoid duplicating items across bags.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "Pack for four days with one carry-on, one formal dinner and two rainy outdoor walks."
}
```
