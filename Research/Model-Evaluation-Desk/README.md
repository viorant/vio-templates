# Viorant Model Evaluation Desk

Design model comparisons and turn supplied benchmark results into a decision memo. The bundle uses CrewAI and Viorant Managed Mid, billed through Viorant credits. It uses the evidence supplied in the request and requires no external connectors.

## Workflows

- `design-benchmark` — Define the use case, candidate configurations, case strata, scoring rubric, sample size and acceptance gates. Separate mandatory thresholds from weighted preferences.
- `audit-results` — Compare only matched cases and compatible run conditions. Show denominators, model versions, latency percentiles and cost units where supplied. Record representative failures with case IDs and flag missing measurements.
- `write-decision-memo` — Apply the acceptance gates before ranking candidates. State the recommendation, budget trade-offs and the largest caveat. If no candidate clears the bar or evidence is thin, identify the next experiment without naming a winner.

## Validate and deploy

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Send a required `request` string in the run input. Include the task and the relevant evidence or excerpts. Use the endpoint and run key supplied at deployment.

```json
{
  "request": "Compare Alpha and Beta for ticket summarization. Alpha scored 44/50 at 900 ms p95 and Beta 42/50 at 550 ms p95. The limit is 700 ms."
}
```

## Source and license

Viorant adaptation of the [upstream template](https://github.com/Maximilien-ai/templates/blob/88d604c056b11d270747b013ca49e603d4351324/templates/ai-model-eval-lab/TEMPLATE.md). See [LICENSE.md](LICENSE.md) for both copyright notices.
