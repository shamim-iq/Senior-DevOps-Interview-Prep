# Q04 | Blob reads fail from a peered VNet

28 December 2026 | 8/10 | Subjective acceptance 75%

| Azure | AWS comparison |
|---|---|
| Private Endpoint | Interface VPC endpoint with private IPs |
| Private DNS zone linked to VNets | Route 53 private hosted zone associated with VPCs |
| Storage service endpoint | Similar purpose to an S3 gateway endpoint, different configuration |

**Scenario.** Same identity, public network access disabled. VM A resolves the storage hostname to 10.0.2.5 and succeeds. VM B gets 20.60.45.12 and fails.

**Interview answer.** Peering provides connectivity but does not share DNS zone links. Keep public access disabled. Verify the companydata A record in `privatelink.blob.core.windows.net` points to the endpoint NIC at 10.0.2.5. With Azure-provided DNS, link VNet B to the existing zone. With custom DNS, check forwarding to a resolver that can see the zone. Reuse the reachable endpoint in A.

```mermaid
flowchart TD
    A["Resolve normal Blob hostname from B"]:::start --> B{"Returns 10.0.2.5?"}:::decision
    B -->|No| C["Check zone link, record and resolver"]:::inspect
    C --> A
    B -->|Yes| D["Test TCP 443 across peering"]:::action
    D --> E["Confirm authenticated read of known blob"]:::success
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;

- `nslookup companydata.blob.core.windows.net` checks DNS. Keep this standard hostname in application code.
- `nc -zv companydata.blob.core.windows.net 443` checks TCP. Read a known configuration through the application and verify its version.
- A service endpoint requires subnet configuration. It retains the public destination and uses the Microsoft backbone. A public DNS result alone proves neither service endpoint use nor internet traversal.

[Storage DNS](https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints) · [Service endpoints](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview)
