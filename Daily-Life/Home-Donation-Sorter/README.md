# Viorant Home Donation Sorter

Group household items into donation batches using recipient acceptance rules.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Match each item’s category and condition to supplied acceptance rules. List keep, eligible donation or check first, with the relevant rule. Group eligible items by destination and note preparation or appointment requirements from the supplied records.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "The charity accepts clean clothes and boxed dishes, but not mattresses. Sort the bags and boxes listed below."
}
```
