# Q02 | Missing runbook warnings

Bedrock Knowledge Bases uses Titan V2, OpenSearch and 500-token chunks without overlap. Answers omit warnings and include irrelevant content. Should we switch to 5,000 tokens and 20 results? Diagnose, redesign and validate.

**19 December 2026 | 7.5/10 | 70% subjective answer acceptance**

Credit for boundary loss, rejecting the blanket size increase, parent-child retrieval, overlap, source attribution and human checks. Deduct 1 for missing evidence isolation and a concrete runbook design, 0.5 for mechanism errors and 1 for missing comparative quality, latency and cost measurements.

## Interview answer

I would trace one failing question from source to answer. If a warning in a PDF callout disappears during extraction, fix parsing first. If it survives but is absent from Bedrock Retrieve results, inspect boundaries, filters and ranking. If Claude received it and omitted it, investigate generation instructions.

For example, keep "Do not restart both replicas together" with the restart steps. Preserve section headings and numbered lists during preprocessing. Test hierarchical chunking so a precise child match brings back the parent procedure with its warning. Check that both really share a parent. Compare with modest fixed overlap using the same source snapshot.

```mermaid
flowchart TD
 A["Check extracted runbook"]:::start --> B{"Warning reached model?"}:::decision
 B -->|No| C["Trace parsing, chunks and retrieval"]:::inspect
 B -->|Yes| D["Inspect generation instructions"]:::action
 C --> E["Retest warning, latency and cost"]:::success
 D --> E
 classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
 classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
 classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
 classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
 classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
```

- Overlap repeats boundary text. It does not force adjacent retrieval. Metadata such as service, environment, version and source supports filtering and citations. Chunk text carries the actual instructions.
- Bedrock provides semantic splitting without a separate agent. A reranker reorders results. A cutoff determines how many reach generation.
- Twenty full 5,000-token chunks could supply 100,000 tokens before trimming. Neither larger nor smaller settings guarantee correctness.

Replay labeled prompts against baseline and candidate with the same model and prompt. Compare procedure and warning retrieval at K, mandatory warnings present in final answers, irrelevant passages, p95 latency and cost per query including reranking. Require critical warnings to pass and stay within agreed budgets. Keep human review. PII filters address a separate risk.

[AWS chunking](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-chunking.html)
