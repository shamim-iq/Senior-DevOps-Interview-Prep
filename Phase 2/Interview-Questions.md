# Questions from a recent interview

Recorded 26 December 2026. All 21 points start unassessed. Use the IDs across topics. Ask one realistic scenario at a time and use follow-ups for missing detail. Distinguish personal experience from proposed designs.

When asked, append the question ID and date. After evaluation, tick each assessed point and link the answer. Track weak points in the topic revision list until retested. Score each answer once.

## Terraform and IaC security

- [ ] T1 Which Terraform scanners did you run in CI/CD, where did they run and what blocked deployment?
- [ ] T2 A tag change produces a surprising plan. How do you identify dangerous changes before approval?
- [ ] T3 How do Checkov and Conftest differ? How would you enforce a custom rule using Rego?

## Database migration and rollback

Review [Expand and Contract with Flyway](cicd/Expand-and-Contract.md) for D1–D4 and F1–F3, F5–F6. This reference carries no score.

- [ ] D1 A release fails after changing the schema and accepting writes. How do you roll back the application without losing data? Partial discussion [Azure Q09](azure/questions/Q09-aks-release-recovery.md), 29 December 2026. Retest required.
- [ ] D2 How does Expand and Contract keep old and new releases compatible? Partial discussion [Azure Q09](azure/questions/Q09-aks-release-recovery.md), 29 December 2026. Retest required.
- [ ] D3 How do you keep old and new columns consistent during backfill and live writes?
- [ ] D4 What evidence makes it safe to execute Contract?
- [ ] D5 Could AWS DMS replace Flyway here? Explain their different purposes.

## Flyway and CI/CD

- [ ] F1 How would you automate Flyway migrations in GitHub Actions or Jenkins?
- [ ] F2 How would you use OIDC and AWS Secrets Manager to supply database credentials securely?
- [ ] F3 What proves that the intended migration completed successfully?
- [ ] F4 How would you monitor migration progress, execution status and database performance?
- [ ] F5 How would you generate and publish a migration report for DBA review?
- [ ] F6 Which decisions and tasks belong to developers, DevOps engineers and DBAs?

## RAG architecture and scalability

- [ ] R1 How did you scale S3, Bedrock Knowledge Bases, Titan Embeddings V2 and OpenSearch? Which changes did you implement yourself?
- [ ] R2 A burst of uploads overwhelms ingestion. How would you protect the workflow?
- [ ] R3 Where would SQS or Kafka fit, and what would justify either choice?
- [ ] R4 How would you control ingestion concurrency, batch size and retries?
- [ ] R5 How does OpenSearch Serverless scale indexing and search compared with provisioned OpenSearch?
- [ ] R6 How would you handle concurrent user requests and Bedrock API throttling?
- [ ] R7 Which metrics would pinpoint the bottleneck across ingestion, retrieval and generation?
