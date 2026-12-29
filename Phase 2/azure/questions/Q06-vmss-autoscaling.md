# Q06 | Orders cannot scale beyond four VMs

29 December 2026 | 7.5/10 | Subjective acceptance 70%

| Azure | AWS comparison |
|---|---|
| VM Scale Sets with Azure Monitor autoscale | EC2 Auto Scaling group with scaling policies |
| Autoscale default | Metric fallback, unlike ASG desired capacity |
| Zone-spanning deployment | ASG spanning multiple AZs |

**Incident.** Four healthy VMs in zone 1. CPU stays at 90% for 15 minutes against a 70% five-minute trigger. P95 rises from 200 ms to 3 s. Minimum 2, default 4, maximum 4. Should we fix capacity at eight in zone 1?

**Spoken answer.** Keep autoscaling. Four already equals the ceiling. Confirm the active profile and run history, check quota, subnet IPs and downstream headroom, then raise the maximum using load-test evidence. The rule sets the scale step. Raising the maximum alone does not request eight VMs.

```mermaid
flowchart TD
    A["High CPU and P95"]:::start --> B{"At maximum?"}:::decision
    B -->|Yes| C["Check headroom and raise cap"]:::action
    B -->|No| D["Inspect rule, cooldown and scaling errors"]:::inspect
    C --> E["Verify new healthy backends"]:::action
    E --> F["Check P95 and errors at comparable traffic"]:::success
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;

- **Capacity.** Minimum bounds scale-in, without guaranteeing healthy VMs. If metrics cannot be read, default raises capacity below four to four. It does not reduce six to four.
- **Stability.** Example policy to load-test: add two above 70% for five minutes, remove one below 35% for 15 minutes. Allow cooldown for startup and metric stabilization. Drain before removal.
- **Resilience.** Availability sets separate fault and update domains. For zone failure, distribute across zones and size surviving zones for peak demand. Bring healthy capacity online before draining old instances. Verify gateway resilience too.

[Autoscale settings](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-understanding-settings) | [Availability sets](https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview)
