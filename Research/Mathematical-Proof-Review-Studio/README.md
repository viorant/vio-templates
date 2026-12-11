# Viorant Mathematical Proof Review Studio

Review proof attempts for hidden assumptions, unsupported steps and counterexamples. The bundle uses CrewAI and Viorant Managed Mid, billed through Viorant credits. It uses the evidence supplied in the request and requires no external connectors.

## Workflows

- `frame-claim` — Restate the claim with quantifiers, definitions and domain. Map relevant supplied results to their hypotheses and flag any missing assumptions.
- `audit-proof` — Verify each inference against prior steps or named results. Check boundary and degenerate cases. When proposing a counterexample, verify both the hypotheses and the failed conclusion.
- `summarize-status` — Classify the argument as established, partial or refuted. Identify the first unsupported step and the smallest useful repair, refinement or next lemma.

## Validate and deploy

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Send a required `request` string in the run input. Include the task and the relevant evidence or excerpts. Use the endpoint and run key supplied at deployment.

```json
{
  "request": "Review the claim that every continuous function on an open interval is uniformly continuous. Consider f(x) = 1/x on (0, 1)."
}
```

## Source and license

Viorant adaptation of the [upstream template](https://github.com/Maximilien-ai/templates/blob/88d604c056b11d270747b013ca49e603d4351324/templates/mathematics-proof-studio/TEMPLATE.md). See [LICENSE.md](LICENSE.md) for both copyright notices.
