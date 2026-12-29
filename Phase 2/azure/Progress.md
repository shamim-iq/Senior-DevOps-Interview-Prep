# Azure revision

[Phase 2 calendar](../README.md) | [Feedback](Feedback.md) | [Answers](questions/)

2026-12-25 through 2026-12-27 IST

10 assessed | Average 7.55/10 | Subjective acceptance 70.5% | Overall readiness pending

## Interview approach agreed 26 December

AWS is the primary background. Ask one realistic Azure scenario at a time. Lead feedback with a short table comparing the Azure service, closest AWS equivalent and the important operational difference. Use diagrams when helpful. Test Azure-native implementation decisions for Azure DevOps roles. Record personal ownership, team contributions and hypothetical designs separately.

Shamim_Senior_DevOps_SRE.pdf describes work across clouds. Probe the Azure portion of pipeline delivery, Terraform modules, AKS operations and scaling. Ask what the candidate actually changed in VNet, NSG, Blob Storage, RBAC and Azure Monitor. Verify the basis of claimed improvements. Do not attribute combined AWS/Azure or GitHub Actions/Azure DevOps totals to Azure alone. Treat additional services as scenario practice unless hands-on work is established.

## Minimum coverage (10/12)

- [x] ✅ 2026-12-25 | [Q01](questions/Q01-environment-isolation.md) | Subscriptions, resource groups and governance
- [x] ✅ 2026-12-25 | [Q02](questions/Q02-app-service-blob-access.md) | Entra ID, RBAC and managed identity
- [x] ✅ 2026-12-25 | [Q03](questions/Q03-vnet-routing.md) | VNets, routes and NSGs
- [x] ✅ 2026-12-25 | [Q04](questions/Q04-private-endpoint-dns.md) | Private endpoints and DNS
- [x] ✅ 2026-12-26 | [Q05](questions/Q05-application-gateway-probes.md) | Load Balancer and Application Gateway
- [x] ✅ 2026-12-26 | [Q06](questions/Q06-vmss-autoscaling.md) | VMs, scale sets and zones
- [x] ✅ 2026-12-26 | [Q07](questions/Q07-blob-recovery.md) | Storage and backup
- [x] ✅ 2026-12-26 | [Q08](questions/Q08-key-vault-access.md) | Key Vault access
- [x] ✅ 2026-12-27 | [Q09](questions/Q09-aks-release-recovery.md) | ACR and image delivery
- [x] ✅ 2026-12-27 | [Q10](questions/Q10-aks-pending-private-acr.md) | AKS identity and networking
- [ ] 2026-12-27 | Q11 | Azure Monitor and Log Analytics
- [ ] 2026-12-27 | Q12 | Regional recovery and cost

## Essential checks (0/6)

Assess within scheduled scenarios or add a focused follow-up. Link each demonstrated aspect to its answer.

- [ ] Q01 | Terraform modules, state separation, reviewed plans and evidence for time saved
- [ ] [Q02](questions/Q02-app-service-blob-access.md), [Q08](questions/Q08-key-vault-access.md) | Azure DevOps service connections, pipeline identity, RBAC scope and secrets
- [ ] [Q07](questions/Q07-blob-recovery.md) | Blob data access, private connectivity and recovery
- [ ] [Q09](questions/Q09-aks-release-recovery.md) | Azure Pipelines YAML, agents, artifacts, SAST, DAST, Trivy, approvals and Helm rollback
- [ ] [Q10](questions/Q10-aks-pending-private-acr.md), Q11 | AKS node pools, HPA, Cluster Autoscaler, Azure Monitor alerts and incident evidence
- [ ] Q12 | Azure SQL recovery and private connectivity

## AKS-focused cases agreed 29 December

Use one production AKS service across Q09-Q12. In every case assess the cluster decision first, then connect release history, telemetry and recovery or cost to that decision. Give AKS operations the most time and weight. Ask one case at a time, with short follow-ups only for missing evidence. Preserve both role perspectives, AWS comparisons and personal ownership checks. Score each case once.

| Case | Primary incident | Integrated follow-ups |
|---|---|---|
| Q09 | AKS returns 5xx after a Helm release with different QA and production digests | Running image evidence, Helm rollback, Azure Monitor recovery criteria and regional fallback decision. Cover Azure Repos, YAML stages/jobs/steps, hosted versus private agents, service connections, private ACR, artifacts, approvals, SonarQube SAST, Trivy and DAST. |
| Q10 | New AKS node pool cannot start replicas under load | Separate scheduling, image pull and workload identities. Trace private DNS, subnet capacity, network rules and ACR access. Interpret HPA and Cluster Autoscaler events, safe rollout, zone headroom and cost. |
| Q11 | AKS latency rises after a release despite healthy pods | Correlate pipeline and Helm history with Azure Monitor, Container Insights, Log Analytics, KQL, alerts and application traces. Distinguish node or pod saturation from Azure SQL latency. Justify rollback, scaling or failover and manage telemetry costs. |
| Q12 | Regional outage affects AKS and Azure SQL | Set RTO/RPO and compare recovery costs. Restore AKS capacity, identities, private DNS and connectivity, ACR image availability, Helm release, SQL data consistency and traffic routing. Verify with monitoring and rehearse failback. |

Check outstanding essentials before the final review. Use relevant follow-ups for prior gaps without repeating demonstrated skills. Keep Terraform paused.

## Pending

28 December override. Finish Azure and consolidate feedback before returning to Terraform Q01.

Q11. After a Helm release all 16 Orders pods are ready, CPU is 35%, traffic is steady and P95 rises from 200 ms to 2 s. Azure SQL CPU is 40%. How would you isolate the bottleneck using Azure Monitor, Container Insights, Log Analytics and traces, decide mitigation and verify recovery?

## Attempts

| Date | Evidence | Score | Estimate | Recovery |
|---|---|---|---|---|
| 2026-12-27 | [Q01](questions/Q01-environment-isolation.md) | 7.5/10 | 70% | First attempt |
| 2026-12-27 | [Q02](questions/Q02-app-service-blob-access.md) | 7.5/10 | 70% | First attempt |
| 2026-12-27 | [Q03](questions/Q03-vnet-routing.md) | 7/10 | 65% | First attempt |
| 2026-12-28 | [Q04](questions/Q04-private-endpoint-dns.md) | 8/10 | 75% | Partial verification improvement |
| 2026-12-28 | [Q05](questions/Q05-application-gateway-probes.md) | 8/10 | 75% | Application path check improved |
| 2026-12-29 | [Q06](questions/Q06-vmss-autoscaling.md) | 7.5/10 | 70% | First attempt |
| 2026-12-29 | [Q07](questions/Q07-blob-recovery.md) | 7.5/10 | 70% | AWS-primary only. Azure coaching 6.5/10 excluded |
| 2026-12-29 | [Q08](questions/Q08-key-vault-access.md) | 8/10 | 75% | Q02 partial recovery. Azure coaching 7/10 excluded |
| 2026-12-29 | [Q09](questions/Q09-aks-release-recovery.md) | 7/10 | 65% | Azure coaching 6.5/10 excluded |
| 2026-12-30 | [Q10](questions/Q10-aks-pending-private-acr.md) | 7.5/10 | 70% | Azure coaching 7/10 excluded |

## Revision

- [ ] [Q10](questions/Q10-aks-pending-private-acr.md) | Retest pool ceiling, requests and authenticated pull evidence.

- [ ] [Q09](questions/Q09-aks-release-recovery.md) | Retest digest evidence, rollback compatibility, YAML gates and customer verification.

- [ ] [Q08](questions/Q08-key-vault-access.md) | Retest rotation overlap and fresh connection checks.

- [ ] [Q07](questions/Q07-blob-recovery.md) | Retest retention, scoped recovery permissions and authenticated private reads.

- [ ] [Q06](questions/Q06-vmss-autoscaling.md) | Retest metric fallback, cooldown and zone loss capacity.

- [ ] [Q05](questions/Q05-application-gateway-probes.md) | Retest listener, pool and probe configuration.

- [ ] [Q04](questions/Q04-private-endpoint-dns.md) | Service endpoints and authenticated Blob reads remain open after Q07.

- [ ] [Q03](questions/Q03-vnet-routing.md) | Retest route selection, effective rules and proof of application recovery.

- [ ] [Q02](questions/Q02-app-service-blob-access.md) | Q08 improved role selection. Retest caller, scope and recovery.

- [ ] [Q01](questions/Q01-environment-isolation.md) | Retest state isolation, target checks and personal delivery evidence.

- [ ] Retest identified gaps independently
- [ ] Review readiness and remaining gaps at the deadline

## Recent interview practice

Use [the shared checklist](../Interview-Questions.md) for T1-T3 and D1-D4 where relevant to Q09 pipeline gates and rollback. Check existing evidence first and ask only outstanding points or targeted retests.
