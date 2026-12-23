# Q07 | Private API timeout

Q07. An API works on localhost but a remote client times out by hostname. How would you isolate DNS, routing, listener binding, firewall and TLS issues and verify private access safely?

**23 December 2026 | 6.5/10 | 60% subjective answer acceptance**

Credit for DNS, loopback versus wildcard binding, client egress, stateful security groups and certificate validity. Deduct 1 for missing listener and TCP evidence, 1 for broad firewall scope and missing return-path checks, 1 for using ping as HTTP verification and 0.5 for the cache detour and imprecise refusal diagnosis.

## Interview answer

Local HTTP 200 proves only local success. DNS returned the expected IP. A TCP connect timeout points toward dropped traffic or an unreachable path. Refusal usually means a TCP reset from a closed port or active rejection. Neither identifies a specific firewall. Browser and CDN caches cannot explain this direct connection timeout.

```bash
# Server: listener address and active UFW rules
sudo ss -ltnp 'sport = :8080'
sudo ufw status numbered
# Client: selected route, connection phase and HTTP result
ip route get 10.0.2.15
curl -v --connect-timeout 5 http://orders.internal.company.com:8080/health
```

127.0.0.1 accepts loopback only. Bind to the private IP if practical. 0.0.0.0 listens on all local IPv4 interfaces. Check other host filtering if UFW is inactive.

```mermaid
flowchart TD
 A["Retry from real client"]:::start --> B{"TCP connected?"}:::decision
 B -->|No| C["Check listener, routes and filtering"]:::inspect
 B -->|Yes| D["Check protocol, TLS and HTTP"]:::action
 C --> E["Verify intended access and denied sources"]:::success
 D --> E
 classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
 classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
 classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
 classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
 classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
```

Confirm client egress and server ingress TCP 8080 from the intended client security group. Security groups track replies. Check both subnet routes and stateless ACLs in both directions including return traffic to client ephemeral ports.

Only if UFW is the confirmed blocker, a scoped change is:

```bash
sudo ufw allow proto tcp from 10.0.3.20 to 10.0.2.15 port 8080
```

For HTTPS verify the TLS termination point, port, hostname, expiry and trust chain. Repeat the original client request, confirm HTTP 200 and expected body, and ensure an unauthorized source remains blocked.

[Ubuntu firewall](https://documentation.ubuntu.com/server/how-to/security/firewalls/) | [AWS VPC](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html)
