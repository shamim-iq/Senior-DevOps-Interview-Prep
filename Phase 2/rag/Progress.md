# RAG revision

[Phase 2 calendar](../README.md) | [Feedback](Feedback.md) | [Answers](questions/)

2026-12-15 through 2026-12-16 IST

3 main questions and 1 follow-up | Main average 7.83/10 | Subjective acceptance estimate 73.3% | Architecture sound, design comparison needs retest

## Minimum coverage (3/5)

- [x] âœ… 2026-12-15 | [Q01](questions/Q01-bedrock-runbooks.md) | End-to-end architecture and component ownership
- [x] ✅ 2026-12-15 | [Q02](questions/Q02-runbook-chunking.md) | Chunk boundaries and metadata
- [x] ✅ 2026-12-15 | [Q03](questions/Q03-hybrid-retrieval.md) | Embeddings, vector search and reranking
- [ ] 2026-12-16 | Q04 | Stale document diagnosis and synchronization
- [ ] 2026-12-16 | Q05 | Grounding, evaluation and access isolation

## Required areas (7/15)

These checks detail the five scenarios. Link each assessed item to its evidence. Use brief follow-ups for missing parts, without scoring the same answer twice. Cross-link MCP and Bedrock evidence where appropriate.

- [x] âœ… [Q01](questions/Q01-bedrock-runbooks.md) | RAG fundamentals, architecture and design decisions
- [x] ✅ [Q01.1](questions/Q01.1-runbook-format.md) | RAG vs fine-tuning vs prompt engineering
- [x] ✅ [Q02](questions/Q02-runbook-chunking.md) | Ingestion, preprocessing, chunking, overlap and metadata
- [x] ✅ [Q03](questions/Q03-hybrid-retrieval.md) | Embeddings, dimensions, vector stores, indexing and similarity search
- [x] ✅ [Q03](questions/Q03-hybrid-retrieval.md) | Semantic, keyword and hybrid search, Top-K, thresholds, bi-encoders, cross-encoders and reranking
- [ ] Q05 | Authentication, authorization, IAM, document isolation, guardrails and prompt injection
- [ ] Q05 | Grounding, hallucination prevention, attribution, conflicting or missing evidence
- [ ] Q05 | Known-answer tests and RAGAS faithfulness, answer relevancy, context precision and recall
- [ ] Q04 | CI/CD, incremental ingestion, versioning, synchronization and rollback
- [ ] Q04 | Monitoring, logging, tracing, alerting and production diagnosis
- [ ] Q04 | Scaling, high availability, resilience and failure recovery
- [ ] Q03 | Latency, caching, token consumption and cost
- [ ] Q03 | Conceptual choice among Adaptive, Corrective, Agentic and Graph RAG
- [x] âœ… [Q01](questions/Q01-bedrock-runbooks.md) | Bedrock Knowledge Bases, MCP integration and a practical DevOps use case
- [x] âœ… [Q01](questions/Q01-bedrock-runbooks.md) | End-to-end project ownership, alternatives and trade-offs

## Interview calibration

A [4.5-year DevOps/SRE candidate](https://medium.com/@rssrivastavarohan/interview-experience-of-booking-com-c0cb116ed2f4) describes AWS security and incident simulations. A [Siemens DevOps candidate](https://medium.com/@sre-devops-interview/siemens-devops-engineer-interview-experience-questions-fd39d76101d2) describes fundamentals and implementation questions. The latter's tenure is unconfirmed. These self-reports inform style and depth only. Neither establishes RAG question frequency.

Supplement the course when needed with [Bedrock retrieval](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html), [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture), [RAGAS metrics](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/) and [prompt attack filters](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html). For missing topics give a short conceptual refresher before the relevant follow-up.

## Reading before each question

Q01 reading completed on 15 December 2026. First attempt assessed. Before each RAG question, share the relevant links from [Theory](https://github.com/shamim-iq/RAG-Course/tree/main/Theory) and wait for the user to finish. Reading alone does not count as an attempt.

- Q01. 00_start_here_rag_fundamentals.md sections 1-3 and 8-11, then 05_aws_bedrock_knowledge_bases.md first three sections and managed responsibilities. Optional 00_chunk_storage_demo.md.
- Q02. 02_document_processing_and_chunking.md and 02_choosing_a_chunking_strategy.md.
- Q03. 03_retrieval_methods.md and 04_scoring_and_reranking.md.
- Q04. 05_aws_bedrock_knowledge_bases.md and bedrock-rag-security/01-bedrock-knowledge-base.md.
- Q05. 06_evals_and_groundedness.md and bedrock-rag-security/03-document-level-authorization.md.

## Paused 19 December 2026 | Resume here after MCP when requested

Q03.1. Hybrid search improves code hits from 12/20 to 19/20, but paraphrase hits fall from 19/20 to 14/20. Would you roll out globally? How would you test a safer alternative within latency and cost limits? Keep caching and RAG variants open for separate coverage.

Reserved for Q04 after the restart requested on 15 December (unattempted). An updated runbook is in S3, but a Bedrock assistant accessed through an MCP tool still returns old instructions. How would you isolate the cause and verify recovery?

## Attempts

| Date | Evidence | Score | Estimate | Recovery |
|---|---|---|---|---|
| 2026-12-15 | [Q01](questions/Q01-bedrock-runbooks.md) | 8/10 | 75% | First attempt |
| 2026-12-16 | [Q01.1](questions/Q01.1-runbook-format.md) | 6.5/10 | 60% | Coached follow-up, partial recovery |
| 2026-12-19 | [Q02](questions/Q02-runbook-chunking.md) | 7.5/10 | 70% | Validation needs retest |
| 2026-12-19 | [Q03](questions/Q03-hybrid-retrieval.md) | 8/10 | 75% | Verification gap persists |

All four attempts average 7.5/10 and 70% subjective acceptance.

## Revision

- [ ] Retest identified gaps independently
- [ ] Review readiness and remaining gaps at the deadline
- [ ] Q01 | Confirm actual runtime call, model versus agent and MCP responsibilities.
- [ ] Retest application instructions, freshness and fine-tuning criteria independently.
- [ ] Q02 | Retest extraction, parent boundaries and measured warning recovery independently.
- [ ] Q03 | Retest ranked retrieval evidence, dimensions and score cutoffs.

## Recent interview practice

Use [the shared checklist](../Interview-Questions.md) for R1-R7 as focused Q04 follow-ups on ingestion bursts and query load. Check existing evidence first and ask only outstanding points or targeted retests.
