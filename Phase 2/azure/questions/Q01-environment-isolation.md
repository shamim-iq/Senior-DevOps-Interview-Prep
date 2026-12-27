# Q01 | Reproduce production in QA without granting production access

27 December 2026 | 7.5/10 | 70% subjective answer acceptance

| Azure | Closest AWS concept | Operational difference |
|---|---|---|
| Management group | Organizations OU | Groups subscriptions for inherited governance. |
| Subscription | AWS account | Billing and access scope within an Entra tenant. |
| Resource group | No direct equivalent | Resources share a management scope and can share a lifecycle. |

**Scenario.** A teammate proposes shared credentials and one resource group for QA and production, distinguished by tags. How would you deploy with Terraform, check isolation and substantiate your contribution?

**Interview answer.** I would reuse a versioned module from separate QA and production roots. Each root gets its own inputs and Azure Blob state. I prefer separate subscriptions for production and nonproduction. A shared subscription can work with separate resource groups and tightly scoped roles.

```mermaid
flowchart TD
    A["Shared Terraform module"]:::start --> B["QA root and QA state"]:::action
    A --> C["Production root and production state"]:::action
    B --> D{"Identity, target and plan match?"}:::decision
    C --> D
    D -->|No| E["Block deployment"]:::caution
    D -->|Yes| F["Apply reviewed plan after required approvals"]:::success
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;
```

- **Access.** Federate each pipeline to a distinct Entra identity. Restrict production service connection use to the production pipeline. Check inherited roles. Give each identity access only to its own state container and required resources.
- **Preflight.** Compare the expected subscription ID with the AzureRM provider configuration and the signed-in context (`az account show --query id -o tsv`). Check the backend separately. Block mismatches before planning.
- **Review.** Use `terraform plan -out=tfplan` and `terraform show tfplan` to check target groups, deletions and replacements. Protect the saved plan and apply that exact artifact after approval.
- **Experience.** Identify what you personally built versus team work. Compare equivalent provisioning runs before and after automation only if records exist.
