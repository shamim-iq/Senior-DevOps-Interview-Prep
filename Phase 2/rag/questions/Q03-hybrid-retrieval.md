# Q03 | Exact error codes in Bedrock

Semantic search returns useful natural-language results but misses ORA-12541 at K=5. Should we raise K to 30 and increase Titan V2 dimensions?

**19 December 2026 | 8/10 | 75% subjective answer acceptance**

Strong hybrid search choice, re-embedding awareness and cost judgment. Deduct 0.5 for missing dimension meaning, 0.5 for conflating scoring with selection and 1 for no measured retrieval comparison. Q02 cost awareness retained. Retrieval verification still needs practice.

## Interview answer

Inspect Retrieve results before generation. Confirm the indexed chunk contains the literal code and the correct runbook passes metadata filters. Dense similarity may favor related database errors over the exact identifier. Check OpenSearch Serverless has a filterable text field and compare HYBRID against SEMANTIC at K=5. Inspect how punctuation and digits are indexed if lexical matches still fail.

A dimension is one number in the embedding. Titan V2 offers 256, 512 or 1,024. More dimensions consume more vector storage without guaranteeing better ranking. A model change generally means re-embedding documents and querying in the same vector space, even at equal dimensions. Match the index dimension to the vectors.

```mermaid
flowchart TD
 A["Exact code and paraphrase tests"]:::start --> B["Compare ranked runbooks at K=5"]:::inspect
 B --> C["Test reranking only if needed"]:::action
 C --> D["Verify hit rate, latency and cost"]:::success
 classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
 classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
 classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
 classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
```

The bi-encoder embeds queries and passages independently. The index retrieves candidates. A cross-encoder scores each query-passage pair. A separate cutoff or result count limits what reaches Claude. Tune thresholds on labeled queries. A reranker cannot recover absent candidates.

Replay the same labeled code and paraphrase queries. Measure the fraction with the expected runbook in the first five separately for each group, plus p95 latency, prompt tokens and cost per query. Groundedness alone can reward a faithful summary of the wrong runbook.

[AWS hybrid search](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-config.html) | [Titan V2](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html)
