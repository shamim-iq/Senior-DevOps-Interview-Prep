# Azure feedback

[Progress](Progress.md)

## 27 December 2026 | [Q01](questions/Q01-environment-isolation.md) | 7.5/10 | 70% subjective estimate

| Azure | Closest AWS concept | Operational difference |
|---|---|---|
| Management group | Organizations OU | Groups subscriptions for inherited governance. |
| Subscription | AWS account | Billing and access scope within an Entra tenant. |
| Resource group | No direct equivalent | Resources share a management scope and can share a lifecycle. |

Strong hierarchy, production isolation and distinct federated identities with scoped RBAC. Deduct 1 for missing state separation and module wiring, 0.75 for missing target verification, 0.5 for no personal contribution or measurement evidence and 0.25 for assuming separate pipelines guarantee isolation. No deduction for choosing one subscription with scoped groups. No personal implementation or savings verified.

## 27 December 2026 | [Q02](questions/Q02-app-service-blob-access.md) | 7.5/10 | 70% subjective estimate

| Azure | AWS equivalent in this scenario |
|---|---|
| Federated service connection | GitHub Actions OIDC deployment role |
| App Service managed identity | EC2 instance profile role on Elastic Beanstalk |
| Storage Blob Data Reader on the container | s3:GetObject on required objects |

Correct deployment versus runtime distinction, least privilege and identity lifecycles. Deduct 1 for missing caller evidence and recovery verification, 0.75 for missing the exact container data role and 0.75 for assigning application S3 access to the Beanstalk service role. Retest scope and credential selection in Q08.

## 27 December 2026 | [Q03](questions/Q03-vnet-routing.md) | 7/10 | 65% subjective estimate

| Azure | AWS | Key detail |
|---|---|---|
| VNet system route | VPC local route | Both provide internal routing by default. |
| NSG on subnet or NIC | Security group on ENI | Both are stateful. AWS subnet NACLs are stateless. |

Good Azure default routing, change correlation, NSG placement, statefulness and refusal to expose the database. Deduct 0.5 for AWS local routing, 0.75 for UDR selection, 1 for missing effective path and filtering evidence and 0.75 for missing recovery tests.

## Deadline review, 28 December 2026

Three of twelve assessed, averaging 7.33/10. Sound identity separation and least privilege. Retest deployment targets, runtime access and effective routes with recovery evidence. No independent retests yet. Overall readiness remains open. Resume Q04.

## 28 December 2026 | [Q04](questions/Q04-private-endpoint-dns.md) | 8/10 | 75% subjective estimate

| Azure | AWS comparison |
|---|---|
| Private Endpoint | Interface VPC endpoint with private IPs |
| Private DNS zone linked to VNets | Route 53 private hosted zone associated with VPCs |
| Storage service endpoint | Similar purpose to an S3 gateway endpoint, different configuration |

Correct private NIC, AWS analogy, likely missing VNet link and endpoint reuse. Deduct 1.25 for assuming automatic service endpoints and internet routing, 0.25 for imprecise hostname handling and 0.5 for missing authenticated read verification. Better DNS and TCP testing than Q03. Application recovery remains unproven.

## 28 December 2026 | [Q05](questions/Q05-application-gateway-probes.md) | 8/10 | 75% subjective estimate

| Azure | AWS comparison | Use here |
|---|---|---|
| Load Balancer | NLB | TCP/UDP distribution |
| Application Gateway | ALB | HTTPS termination and path routing |
| Backend pool + backend settings | Target group (approximate) | Targets, upstream protocol, port and probe |

Correct probe mismatch, path routing requirement, AWS comparisons, TLS and recovery through the Orders path. Deduct 1 for pool ownership and probe placement, 0.5 for blanket performance/security claims and WAF placement, 0.25 for ping and 0.25 for the AWS ALB absolute. Better application verification than Q04. Retest probe configuration independently.

## 29 December 2026 | [Q06](questions/Q06-vmss-autoscaling.md) | 7.5/10 | 70% subjective estimate

| Azure | AWS comparison |
|---|---|
| VM Scale Sets with Azure Monitor autoscale | EC2 Auto Scaling group with scaling policies |
| Autoscale default | Metric fallback, unlike ASG desired capacity |
| Zone-spanning deployment | ASG spanning multiple AZs |

Correct ceiling diagnosis, ASG comparison, horizontal versus vertical scaling, multi-zone design and P95 check. Deduct 0.75 for default/minimum semantics, 1 for missing cooldown and scale-in controls, 0.5 for availability set mechanics and 0.25 for missing healthy capacity verification. Retest surviving capacity at Q12.

## 29 December 2026 | [Q07](questions/Q07-blob-recovery.md) | AWS-primary 7.5/10 (70%) | Azure-specific 6.5/10 (60%)

| Azure | AWS comparison |
|---|---|
| Storage account | No direct S3 equivalent. Groups storage services and settings. |
| Blob container and blob | S3 bucket and object |
| Blob versioning | S3 versioning, with different deletion semantics |

Credit for selective promotion, redundancy versus backup, approvals and removing unnecessary delete access. Deduct 0.5 for mixing services with containers, 0.5 for the retention assumption, 0.5 for vague recovery authority and 1 for missing private authenticated verification. Azure coaching deducts a further 0.5 each for missing concrete role scope and version-specific recovery mechanics. Only the primary score and subjective estimate enter averages. Q04 recovery remains unproven.

## 29 December 2026 | [Q08](questions/Q08-key-vault-access.md) | AWS-primary 8/10 (75%) | Azure-specific 7/10 (65%)

| Key Vault object | AWS counterpart |
|---|---|
| Secret | Secrets Manager |
| Cryptographic key | KMS |
| TLS certificate | Certificate Manager (ACM) |

Correct app identity and exact role, no hardcoding, good Event Grid and Functions direction. Deduct 0.5 for missing Reader/Officer distinctions, 1 for rotation continuity and 0.5 for missing fresh DB verification. Secondary coaching deducts 0.5 each for missing explicit runtime retrieval and caller/scope checks. Q02 role selection improved. Verification remains open. Only primary scores enter averages.

## 29 December 2026 | [Q09](questions/Q09-aks-release-recovery.md) | AWS-primary 7/10 (65%) | Azure-specific 6.5/10 (60%)

| Azure | AWS comparison |
|---|---|
| AKS kubelet identity pulling from ACR | EKS EC2 node role pulling from ECR |
| Federated Azure DevOps service connection | CI assuming an IAM role via OIDC |

Credit the final correction to copy the QA image, separate push/pull identities, private agents, Flyway gates and regional restraint. Deduct 1 for rollback before schema compatibility, 0.75 for digest semantics and missing pin, 0.75 for crash evidence, readiness and customer verification, 0.5 for release ownership and scan placement. Azure coaching deducts an additional 0.5 for incomplete YAML and artifact handling. Personal implementation remains unconfirmed. Retest D1 and D2.

## 30 December 2026 | [Q10](questions/Q10-aks-pending-private-acr.md) | AWS-primary 7.5/10 (70%) | Azure coaching 7/10 (65%)

| AKS | EKS comparison |
|---|---|
| Kubelet identity pulling from ACR | EC2 node IAM role pulling from ECR |
| Private DNS zone and ACR private endpoint | Private DNS and ECR interface endpoints |

Credit the correction to prioritize DNS, the shared VNet objection, scheduling versus pull distinction, CNI comparison and latency checks. No deduction for omitted scenario evidence. Deduct 1 for request semantics and missing pool ceiling action, 0.75 for inferring authorization from DNS and missing comparative tests, 0.5 for control plane placement and 0.25 for previous logs before startup. Azure coaching adds 0.5 for missing private endpoint data path verification.

## Ten-question checkpoint

75.5/100 across ten primary attempts. Strong identity separation, private access and incident prioritization. Q08 improved role selection and Q10 challenges incomplete DNS evidence. Retest request-based capacity, authenticated recovery and schema-safe rollback. Two scenarios remain before final review.
