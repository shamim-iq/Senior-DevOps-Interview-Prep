# Q05 | Orders returns 502 after deployment

28 December 2026 | 8/10 | Subjective acceptance 75%

| Azure | AWS comparison | Use here |
|---|---|---|
| Load Balancer | NLB | TCP/UDP distribution |
| Application Gateway | ALB | HTTPS termination and path routing |
| Backend pool + backend settings | Target group (approximate) | Targets, upstream protocol, port and probe |

**Incident.** Payments works. Orders returns 200 locally on port 8080 at /health, but the gateway gets 404 probing /.

**Spoken answer.** I would retain Application Gateway because both services share an HTTPS entry point and require path routing. With every Orders backend marked unhealthy, the gateway returns 502. Confirm the host and path in Backend health. Associate a custom HTTP /health probe with Orders backend settings on port 8080. If settings are shared, isolate the change to Orders. Keep the previous configuration for rollback.

```mermaid
flowchart TD
    A["HTTPS listener and TLS certificate"]:::start --> B{"Path rule"}:::decision
    B -->|Orders| C["Orders pool and HTTP settings on 8080"]:::action
    B -->|Payments| D["Payments pool and settings"]:::action
    E["Custom probe GET /health"]:::inspect -.->|Determines eligibility| C
    C --> F["Healthy Orders targets"]:::success
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;

- The gateway owns the pool. VM scale sets can supply members. The listener accepts frontend traffic. WAF inspects HTTP requests at the gateway before forwarding. Geo-filtering is optional.
- Confirm healthy targets and test a safe request through the real hostname, e.g. `curl -i https://shop.example.com/orders/`. Verify the expected response, unchanged Payments behavior and falling 502 rates. Ping cannot test HTTP.
- AWS ALB can fail open when all registered targets are unhealthy. Avoid generalizing this Azure incident across clouds.

[Azure probes](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-probe-overview) · [AWS target health](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)
