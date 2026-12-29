# Q09 | AKS release fails after a rebuild

29 December 2026 | AWS-primary 7/10 (65%) | Azure-specific coaching 6.5/10 (60%)

| Azure | AWS comparison |
|---|---|
| AKS kubelet identity pulling from ACR | EKS EC2 node role pulling from ECR |
| Federated Azure DevOps service connection | CI assuming an IAM role via OIDC |

**Incident.** QA and production have different image digests for one commit. Four of ten replicas crash, 5xx reaches 28% and SQL schema changed.

**Spoken answer.** Pause promotion, preserve healthy capacity and compare healthy and crashing pods by revision. Verify schema compatibility before routing to an older build. A digest mismatch warrants investigation but does not prove causation.

```mermaid
flowchart TD
    A["Pause rollout and inspect crashes"]:::start --> B{"Previous build safe on live schema?"}:::decision
    B -->|Yes| C["Restore verified revision via release owner"]:::action
    B -->|No or unknown| D["Protect writes and restore compatibility with DBA"]:::caution
    C --> E["Test Orders through gateway"]:::inspect
    D --> E
    E --> F["Confirm healthy replicas, errors and P95"]:::success
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;

### Evidence and mitigation

- `kubectl describe pod <pod> -n prod` checks Image ID, last exit, OOM and probe events. Compare equivalent image platforms and manifest types. Readiness alone cannot restart containers.
- `kubectl logs <pod> -n prod -c orders --previous` checks the last crash for SQL errors or Key Vault denial. Compare secret references and identity without printing values.
- **Helm-owned release only.** Inspect `helm history orders -n prod`. After compatibility checks, `helm rollback orders <good-revision> -n prod --wait` changes production. Verify the revision pins a known image. For Argo CD rendering Helm, revert Git and sync. Abort an active Rollout only if the stable version is safe.
- If incompatible, coordinate a forward fix or additive migration. Preserve new writes. Expand first, synchronize and validate data, retire legacy fields only after the rollback window and dependency checks.
- Verify a real order flow, ready count, restarts, gateway 5xx and P95 in Azure Monitor. No regional outage evidence.

### Prevent recurrence

Azure Repos PR checks run tests and SonarQube SAST. Build once, scan with Trivy, publish to ACR and save the digest, chart version and reports as pipeline artifacts. Run DAST against deployed QA. Gate production through environment approvals. Copy by digest, verify the destination and pin the approved digest in Git.

Use YAML stages for CI, QA and production. Jobs run on agents and contain steps. Use isolated agents with private connectivity for private endpoints. Scope service connections separately. Standard registry RBAC uses AcrPush for publishing and AcrPull for the kubelet. Check repository roles for ABAC registries.

[AKS and ACR](https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration) | [Argo CD and Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/) | [Image digests](https://docs.docker.com/dhi/core-concepts/digests/)
