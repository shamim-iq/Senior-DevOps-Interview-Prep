# Q02 | App Service gets 403 reading configuration

27 December 2026 | 7.5/10 | Subjective answer acceptance 70%

| Azure | AWS equivalent in this scenario |
|---|---|
| Federated service connection | GitHub Actions OIDC deployment role |
| App Service managed identity | EC2 instance profile role on Elastic Beanstalk |
| Storage Blob Data Reader on the container | s3:GetObject on required objects |

**Scenario.** Deployment and connectivity succeed. Blob reads fail. Would granting the pipeline subscription Owner help?

**Spoken answer.** I would keep the pipeline permissions unchanged. Deployment and data access involve separate authorization decisions. I would confirm the application's actual caller before changing any grants.

```mermaid
flowchart TD
    A["Pipeline identity"]:::start --> B["Deploy App Service"]:::action
    B --> C{"Blob request uses intended identity?"}:::decision
    C -->|No| D["Correct credential selection"]:::action
    C -->|Yes| E["Check container data permissions"]:::inspect
    D --> E
    E --> F["Verify configuration read from app"]:::success
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;
```

1. Inspect the 403 error code. Compare the requester object ID in Blob logs, if enabled, with the managed identity principal ID from `az webapp identity show -g <group> -n <app>`. Check the SDK credential and selected client ID for a user-assigned identity.
2. Check effective roles including inheritance. If read access is missing, grant Storage Blob Data Reader on the configuration container to the runtime identity.
3. Allow for propagation. Read a known blob through the app, verify the expected configuration version and check that 403s stop. Avoid logging secrets.

A system-assigned identity shares the resource lifecycle. A user-assigned identity is an independent, reusable workload identity. Federation alone does not identify which principal the pipeline uses.

For Elastic Beanstalk, grant the EC2 instance profile role the required S3 reads. The Beanstalk service role manages the environment.
