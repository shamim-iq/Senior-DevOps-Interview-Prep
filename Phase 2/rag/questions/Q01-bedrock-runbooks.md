# Q01 | Bedrock runbook assistant

Q01. Start with the business need and why RAG was chosen over prompt engineering alone or fine-tuning. Distinguish personal implementation from managed behavior and proposed alternatives. A teammate is taking over your S3, Bedrock Knowledge Bases, Titan, OpenSearch and Claude setup. Walk them through what happens when a document is uploaded and when a developer asks a question from the CLI. Which component handles each step, and where does MCP fit if used?

## 15 December 2026 | 8/10 | 75% subjective answer acceptance

Strong project evidence included separate S3 buckets and knowledge bases, CI/CD triggering ingestion and waiting for completion, targeted tests and quick-create OpenSearch. The generic LangChain example and proposed MCP integration are unconfirmed in production.

## Interview answer

Our on-call teams needed current instructions from their own runbooks. Retrieving relevant passages reduced the amount of text sent per request compared with sending entire manuals. Total cost also includes indexing, storage and retrieval.

CI/CD published documents to S3, started ingestion and waited for completion. Knowledge Bases coordinated parsing, chunking and Titan V2 embeddings. OpenSearch indexed vectors with their source text and metadata. We tested known questions after updates. I used quick create for the AWS-managed store. I would identify exactly which pipeline and access settings I owned.

```mermaid
flowchart TD
 A["📥 CI publishes S3 runbooks"]:::start --> B["Knowledge Base chunks and invokes Titan"]:::action
 B --> C["OpenSearch index"]:::inspect
 D["🔎 Authorized team query"]:::start --> E["Knowledge Base embeds query with Titan"]:::action
 E --> F["Retrieve relevant passages"]:::inspect
 C --> F
 F --> G["✅ Claude generates a grounded answer"]:::success
 classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
 classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
 classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
 classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
```

## Clarifications

- **−0.75** The answer credited both Claude and the knowledge base with retrieval. Claude is a model. An optional Bedrock Agent can orchestrate retrieval. Verify the actual CLI or backend call before claiming an agent. Retrieve returns evidence. RetrieveAndGenerate also invokes a model and returns an answer with citations.
- **−0.75** The prompt cost comparison was useful. Fine-tuning was omitted. For changing facts update the index. Start with prompt instructions for formatting and consider fine-tuning for persistent behavior gaps demonstrated on representative examples.
- **−0.5** Tool wrappers were relevant. MCP standardizes how a host's client discovers and calls server tools. A server can call the Bedrock API behind a permission-checked runbook tool. Decorators are optional.

Cosine depends on index configuration. Reranking reorders candidates and selection can then reduce their number. Separate knowledge bases still require enforced access controls.

[Bedrock retrieval](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-retrieval.html) | [Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html) | [MCP](https://modelcontextprotocol.io/docs/learn/architecture)
