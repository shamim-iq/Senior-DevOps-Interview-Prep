# Q08 | App Service cannot retrieve a database password

29 December 2026 | AWS-primary 8/10 (75%) | Azure-specific coaching 7/10 (65%)

| Key Vault object | AWS counterpart |
|---|---|
| Secret | Secrets Manager |
| Cryptographic key | KMS |
| TLS certificate | Certificate Manager (ACM) |

**Incident.** Deployment succeeded. Private DNS works. Key Vault rejects getSecret with ForbiddenByRbac. The app has Key Vault Reader.

**Spoken answer.** Reader sees metadata only. Check the denied caller object ID against the identity App Service uses. Grant Key Vault Secrets User at the dedicated application vault or appropriate narrower scope. Secrets Officer also manages secrets and is excessive. Keep secrets out of YAML and leave pipeline privileges unchanged.

**App setting example** for a versionless reference using the app identity

`@Microsoft.KeyVault(SecretUri=https://orders.vault.azure.net/secrets/db-password/)`

```mermaid
flowchart TD
    A["Event Grid near-expiry event"]:::start --> B["Function prepares alternate DB login"]:::action
    B --> C["Validate login and publish credential version"]:::inspect
    C --> D["Refresh app references and recycle connections"]:::action
    D --> E{"Fresh query works across instances?"}:::decision
    E -->|Yes| F["Retire old credential after overlap"]:::success
    E -->|No| G["Keep old login valid and revert reference"]:::caution
    classDef start fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef inspect fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef action fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef caution fill:#ffe4e6,stroke:#e11d48,color:#4c0519;

**Rotation.** Configure expiry, an event subscription and an authorized rotation function. Use overlapping credentials where supported, switching username and password together. A single password change can interrupt new connections. Versionless App Service references can cache values for 24 hours. Request a refresh during cutover.

**Verify.** Check successful SecretGet for the app identity and a fresh read-only database query. Log status and correlation IDs only.

[Roles](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide) | [Rotation](https://learn.microsoft.com/en-us/azure/key-vault/secrets/tutorial-rotation) | [References](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references)
