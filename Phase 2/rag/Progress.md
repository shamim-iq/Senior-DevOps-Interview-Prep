# RAG revision

[Phase 2 calendar](../README.md) | [Feedback](Feedback.md) | [Answers](questions/)

2026-12-15 through 2026-12-16 IST

0 assessed | Average N/A | Acceptance estimate N/A | Readiness N/A

## Minimum coverage (0/5)

- [ ] 2026-12-15 | Q01 | End-to-end architecture and component ownership
- [ ] 2026-12-15 | Q02 | Chunk boundaries and metadata
- [ ] 2026-12-15 | Q03 | Embeddings, vector search and reranking
- [ ] 2026-12-16 | Q04 | Stale document diagnosis and synchronization
- [ ] 2026-12-16 | Q05 | Grounding, evaluation and access isolation

## Essential checks (0/2)

Assess within scheduled scenarios or add a focused follow-up. Link each demonstrated aspect to its answer.

- [ ] Grounded answers when sources conflict or evidence is absent
- [ ] Document permissions and retrieval quality measured against known answers

## Reading before each question

Pause Q01 for revision. Before each RAG question, share the relevant links from [Theory](https://github.com/shamim-iq/RAG-Course/tree/main/Theory) and wait for the user to finish. Reading alone does not count as an attempt.

- Q01. 00_start_here_rag_fundamentals.md sections 1-3 and 8-11, then 05_aws_bedrock_knowledge_bases.md first three sections and managed responsibilities. Optional 00_chunk_storage_demo.md.
- Q02. 02_document_processing_and_chunking.md and 02_choosing_a_chunking_strategy.md.
- Q03. 03_retrieval_methods.md and 04_scoring_and_reranking.md.
- Q04. 05_aws_bedrock_knowledge_bases.md and bedrock-rag-security/01-bedrock-knowledge-base.md.
- Q05. 06_evals_and_groundedness.md and bedrock-rag-security/03-document-level-authorization.md.

## Pending

Q01. A teammate is taking over your S3, Bedrock Knowledge Bases, Titan, OpenSearch and Claude setup. Walk them through what happens when a document is uploaded and when a developer asks a question from the CLI. Which component handles each step, and where does MCP fit if used?

Reserved for Q04 after the restart requested on 15 December (unattempted). An updated runbook is in S3, but a Bedrock assistant accessed through an MCP tool still returns old instructions. How would you isolate the cause and verify recovery?

## Attempts

| Date | Evidence | Score | Estimate | Recovery |
|---|---|---|---|---|

## Revision

- [ ] Retest identified gaps independently
- [ ] Review readiness and remaining gaps at the deadline
