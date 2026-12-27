# Azure feedback

[Progress](Progress.md)

## 27 December 2026 | [Q01](questions/Q01-environment-isolation.md) | 7.5/10 | 70% subjective estimate

| Azure | Closest AWS concept | Operational difference |
|---|---|---|
| Management group | Organizations OU | Groups subscriptions for inherited governance. |
| Subscription | AWS account | Billing and access scope within an Entra tenant. |
| Resource group | No direct equivalent | Resources share a management scope and can share a lifecycle. |

Strong hierarchy, production isolation and distinct federated identities with scoped RBAC. Deduct 1 for missing state separation and module wiring, 0.75 for missing target verification, 0.5 for no personal contribution or measurement evidence and 0.25 for assuming separate pipelines guarantee isolation. No deduction for choosing one subscription with scoped groups. No personal implementation or savings verified.
