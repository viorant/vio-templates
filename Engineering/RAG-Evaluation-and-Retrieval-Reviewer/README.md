# Viorant RAG Evaluation and Retrieval Reviewer

Diagnose retrieval and citation failures using supplied RAG evaluation traces. The bundle uses CrewAI and Viorant Managed Mid, billed through Viorant credits. It uses the evidence supplied in the request and requires no external connectors.

## Workflows

- `define-evaluation` — Specify representative queries, expected answers, supporting snippets, abstention cases and documented thresholds for retrieval and answer quality.
- `diagnose-traces` — Compare expected evidence, retrieved ranks, generated claims and citations case by case. Distinguish ingestion, retrieval, ranking, grounding and citation failures. Use denominators when reporting aggregates.
- `prioritize-improvements` — Recommend the smallest change for each evidenced failure class. Design a controlled rerun holding the corpus and benchmark fixed. State the metric and acceptance criterion for each proposal.

## Validate and deploy

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Send a required `request` string in the run input. Include the task and the relevant evidence or excerpts. Use the endpoint and run key supplied at deployment.

```json
{
  "request": "Review case Q7. The expected answer is in document D9, chunk 12, but the retriever returned chunks from D8 and the final answer cited D9."
}
```

## Source and license

Viorant adaptation of the [upstream template](https://github.com/Maximilien-ai/templates/blob/88d604c056b11d270747b013ca49e603d4351324/templates/rag-team/TEMPLATE.md). See [LICENSE.md](LICENSE.md) for both copyright notices.
