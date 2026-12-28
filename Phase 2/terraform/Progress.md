# Terraform revision

[Phase 2 calendar](../README.md) | [Feedback](Feedback.md) | [Answers](questions/)

2026-12-28 through 2026-12-29 IST

0 assessed | Average N/A | Acceptance estimate N/A | Readiness N/A

## Minimum coverage (0/8)

- [ ] 2026-12-28 | Q01 | Providers, aliases and versions
- [ ] 2026-12-28 | Q02 | Modules and environment isolation
- [ ] 2026-12-28 | Q03 | Variables, validation and secrets
- [ ] 2026-12-28 | Q04 | Remote state, locking and interrupted apply
- [ ] 2026-12-29 | Q05 | Plan, drift and lifecycle
- [ ] 2026-12-29 | Q06 | Import and state reconciliation
- [ ] 2026-12-29 | Q07 | Resource identity and moved blocks
- [ ] 2026-12-29 | Q08 | Dependencies and deferred lookups

## Essential checks (0/2)

Assess within scheduled scenarios or add a focused follow-up. Link each demonstrated aspect to its answer.

- [ ] Provider lock files and safe upgrades
- [ ] CI approval of the exact saved plan

## Pending

Q01 issued 28 December. Unanswered and paused until the Azure review is complete. A shared module plans a DR bucket in us-east-1 instead of us-west-2. The root defines aws.dr but the module call only sets source. CI runs terraform init -upgrade with no committed lock file and selects a different allowed AWS provider version. Explain both findings, fix the provider mapping and version workflow, and verify the target before approval.

## Attempts

| Date | Evidence | Score | Estimate | Recovery |
|---|---|---|---|---|

## Revision

- [ ] Retest identified gaps independently
- [ ] Review readiness and remaining gaps at the deadline

## Recent interview practice

Use [the shared checklist](../Interview-Questions.md) for T1-T3 during plan review and pipeline security. Check existing evidence first and ask only outstanding points or targeted retests.
