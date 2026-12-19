# RAG feedback

[Progress](Progress.md)

## 2026-12-15 | [Q01](questions/Q01-bedrock-runbooks.md) | 8/10 | 75% subjective estimate

Strong ingestion ownership, team use case and token reasoning. Deductions cover ambiguous retrieval ownership (0.75), omitted fine-tuning comparison (0.75) and incomplete MCP explanation (0.5). Retest the design decision briefly. No independent MCP or Bedrock score.

## 16 December 2026 | [Q01.1](questions/Q01.1-runbook-format.md) | 6.5/10 | 60% subjective estimate

Credit for retaining retrieval and identifying format as a behavior. Deduct 1 for missing weekly sync versus stale training data, 1.5 for assigning prompt design solely to users, and 1 for proposing a template as training without examples or a measured need. Partial recovery. Q01 unchanged.

## 19 December 2026 | [Q02](questions/Q02-runbook-chunking.md) | 7.5/10 | 70% subjective estimate

Credit for boundary loss, rejecting the blanket size increase, parent-child retrieval, overlap, source attribution and human checks. Deduct 1 for missing evidence isolation and a concrete runbook design, 0.5 for mechanism errors and 1 for missing comparative quality, latency and cost measurements. Retest extraction and comparative evaluation.

## 19 December 2026 | [Q03](questions/Q03-hybrid-retrieval.md) | 8/10 | 75% subjective estimate

Strong hybrid search choice, re-embedding awareness and cost judgment. Deduct 0.5 for missing dimension meaning, 0.5 for conflating scoring with selection and 1 for no measured retrieval comparison. Q02 cost awareness retained. Retrieval verification still needs practice.

## Interim review | 19 December 2026

Paused at Q03.1. Main average 7.83/10 across Q01 to Q03, 7.5/10 including Q01.1. Seven of fifteen areas assessed. Strong on Bedrock ingestion, chunk boundaries, hybrid retrieval and cost trade-offs. Q02 and Q03 both need measurable retrieval checks. Retest application prompts versus fine-tuning and distinguish retrieval from generation. Production readiness remains open pending security, evaluation and recovery scenarios.
