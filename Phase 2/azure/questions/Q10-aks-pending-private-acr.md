# Q10 | Two independent AKS scale-out failures

30 December 2026 | AWS-primary 7.5/10 (70%) | Azure coaching 7/10 (65%)

| AKS | EKS comparison |
|---|---|
| Kubelet identity pulling from ACR | EC2 node IAM role pulling from ECR |
| Private DNS zone and ACR private endpoint | Private DNS and ECR interface endpoints |

**Incident.** HPA requested 16 replicas. Six are ready, four cannot schedule and six on the new pool time out pulling from a public ACR address. Older nodes can pull. Public access is disabled.

**Interview answer.** Protect the six healthy replicas. HPA reacted. A CPU utilization target compares usage with requests. Scheduling checks remaining allocatable CPU against requests. A pool at maximum cannot grow further. Check other eligible pools, quota and IP headroom before adding capacity.

```mermaid
flowchart TD
    A["Inspect events by node pool"]:::start --> B["Insufficient CPU"]:::decision
    A --> C["Image pull timeout"]:::decision
    B --> D["Check requests and eligible pool limits"]:::inspect
    C --> E["Compare node DNS, routes and TCP 443"]:::inspect
    D --> F["Add proven capacity gradually"]:::action
    E --> G["Verify private pull on new node"]:::action
    F --> H["Check ready count, 5xx and P95"]:::success
    G --> H
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;

- **Scheduling.** Use `kubectl describe pod <pod> -n prod` and `kubectl describe node <node>` for events and allocated requests. A container that never started has no previous application logs.
- **DNS.** Node pool subnets share a VNet. A missing zone link alone cannot explain different fresh answers through the same resolver. On both node hosts compare `resolvectl status` and `getent ahostsv4 <registry>.azurecr.io`. Check regional data endpoints too. Inspect custom forwarding, caches and private records in `privatelink.azurecr.io`. No resolver difference was established in the prompt.
- **Connectivity.** Test `curl -I --connect-timeout 5 https://<registry>.azurecr.io/v2/`. An unauthenticated 401 shows reachability only. Check routing and NSGs for timeouts. Verify the kubelet identity and pull authorization separately using a fresh pull.
- **Capacity.** Flat CNI uses VNet addresses for pods. Overlay uses a separate pod CIDR but still needs node IPs. Verify zone distribution and a canary before draining anything. System pools host CoreDNS and other critical pods. Azure manages the control plane separately.

[AKS pool subnets](https://learn.microsoft.com/en-us/azure/aks/node-pool-unique-subnet) | [ACR private access](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-private-link)
