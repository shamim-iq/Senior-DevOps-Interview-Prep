# Q03 | PostgreSQL timeout after a route change

27 December 2026 | 7/10 | Subjective acceptance 65%

| Azure | AWS | Key detail |
|---|---|---|
| VNet system route | VPC local route | Both provide internal routing by default. |
| NSG on subnet or NIC | Security group on ENI | Both are stateful. AWS subnet NACLs are stateless. |

**Scenario.** App VM 10.0.1.10 times out reaching 10.0.2.10 on TCP 5432. A database subnet peer connects. Both subnets are in 10.0.0.0/16.

**Interview answer.** Keep the database private and retain NSGs. A successful local connection confirms a working listener for that peer. Compare the changed route with the effective routes on both NICs. Check the actual next hop in both directions before reverting the offending change.

```mermaid
flowchart TD
    A["Network Watcher Next hop both ways"]:::start --> B{"Expected path?"}:::decision
    B -->|No| C["Check UDR and appliance forwarding"]:::inspect
    B -->|Yes| D["Check effective NSGs and host firewall"]:::inspect
    C --> E["Correct confirmed fault only"]:::action
    D --> E
    E --> F["Verify TCP and a database query from app"]:::success
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;

- **Selection.** Longest matching prefix wins here. A /0 UDR loses to the /16 VNet route. A 10.0.2.0/24 UDR wins and drops traffic if its next hop is None. For identical prefixes here, UDR wins over the system route.
- **Evidence.** Use Network Watcher IP flow verify for app outbound and database inbound TCP 5432. Inspect both subnet and NIC rules. Traceroute alone cannot identify the Azure route or rule.
- **Recovery.** Preserve intentional firewall routing. Repeat `nc -zv 10.0.2.10 5432` from the application VM, run a read-only query through the app and confirm timeout rates recover.
