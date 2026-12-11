# Viorant Testimonial Permission Tracker

Track whether client testimonials have permission for specific uses.

Viorant Managed Mid uses Viorant credits. This template uses the evidence supplied in the request.

## Output

Record the quote reference, documented permission, permitted channels, attribution choice and any expiry or revocation. Mark review required when consent or scope is ambiguous. Return a ledger and identify precisely which permissions are missing.

## Deploy on Viorant Cloud

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Supply the required `request` string when invoking the deployment. The deployment prints the endpoint and request contract.

```json
{
  "request": "A client approved use of a quote in proposals only and wants initials. Check whether the quote can appear on the website."
}
```
