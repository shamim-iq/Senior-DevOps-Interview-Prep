# Q07 | Recover two configuration blobs

29 December 2026 | AWS-primary 7.5/10 (70%) | Azure-specific coaching 6.5/10 (60%)

| Azure | AWS comparison |
|---|---|
| Storage account | No direct S3 equivalent. Groups storage services and settings. |
| Blob container and blob | S3 bucket and object |
| Blob versioning | S3 versioning, with different deletion semantics |

**Incident.** A pipeline overwrote application.json and deleted database.json. Versioning and seven-day soft delete were already enabled. Preserve newer writes to unrelated blobs and keep public access disabled.

**Spoken answer.** Pause the faulty deployment. Keep the app read-only. From a private runner, use an approved recovery identity with container-scoped version read/list and destination write access. Storage Blob Data Contributor works but includes delete. Prefer a narrower role where practical.

```mermaid
flowchart TD
    A["Find last verified versions of both files"]:::start --> B{"Required version itself soft-deleted?"}:::decision
    B -->|Yes| C["Undelete within retention"]:::action
    B -->|No| D["Copy selected version to original name"]:::action
    C --> D
    D --> E["Compare checksums and test private app reads"]:::success
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;

- **Overwrite.** Promote the verified prior application.json. **Deletion.** Deleting the base database.json leaves its former current version as a previous version. Promote it. Ordinary previous versions do not expire under the seven-day soft-delete timer.
- **Verify.** Resolve the standard Blob hostname from the app network to the private endpoint IP. Read both files with the app identity, check the expected content and healthy behavior without exposing secrets.
- **Prevent.** Review exact file changes, block unintended deletes, validate content and require conditional writes to prevent overwriting intervening updates.
- **Redundancy.** LRS uses one datacenter. ZRS spans primary-region zones. GRS and GZRS add asynchronous replication to a second region using LRS there. Deletions replicate too.

[Versioning and soft delete](https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-blob-overview) | [Redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
