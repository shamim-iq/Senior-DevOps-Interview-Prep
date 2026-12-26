# Expand and Contract with Flyway

**How would you automate Expand and Contract through CI/CD while keeping application deployment and rollback safe?**

Reference supplied on 26 December 2026 · Unassessed

We use two pipelines. The database pipeline prepares a schema that supports both application versions. The application release pipeline can then deploy or roll back independently.

1. **Plan.** Developers and DBAs design backward-compatible changes and commit versioned SQL scripts to GitHub.
2. **Expand.** The DBA manually triggers the migration pipeline. GitHub Actions assumes an AWS role through OIDC and retrieves database credentials from AWS Secrets Manager for Flyway. Flyway validates migration history and applies pending expansion scripts. Keep destructive scripts out of this run.
3. **Keep data consistent.** Developers and DBAs backfill existing rows and verify that writes remain visible to both versions, including writes made after deployment.
4. **Approve.** The DBA reviews migration reports and approves the release through GitHub Environment protection rules.
5. **Deploy.** The application pipeline checks the required schema version before deploying to EKS or AKS. A failed check blocks deployment.
6. **Roll back if needed.** Restore the previous application version, retain the expanded schema and verify that the older version can read recent writes.
7. **Contract.** After a stable rollback window (for example, seven days), verify data consistency and confirm that no service or job still uses the old columns. The DBA triggers the same migration pipeline with a separately approved contraction script.

## Execution flow

```mermaid
flowchart TD
    A["Versioned SQL"]:::start --> B["DBA triggers Flyway expansion"]:::action
    B --> C{"Data verified, release approved and schema compatible?"}:::decision
    C -->|No| D["Hold release"]:::caution
    C -->|Yes| E["Deploy to EKS or AKS"]:::action
    E --> F{"Release healthy?"}:::decision
    F -->|No| G["Roll back app only and verify writes"]:::caution
    F -->|Yes| H{"Window closed and legacy use gone?"}:::decision
    H -->|No| I["Keep both columns in sync"]:::inspect
    I --> H
    H -->|Yes| J["DBA runs approved contraction"]:::success
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;
```

**Ownership.** Terraform manages infrastructure. Flyway applies schema migrations. Developers and DBAs own schema design and data integrity. DevOps owns pipeline automation, security, approvals and deployment.

**Benefit.** Keeping schema changes separate from Terraform-managed infrastructure avoids recreating the database or changing infrastructure during an application rollback. Backward-compatible writes protect recent data until contraction.
