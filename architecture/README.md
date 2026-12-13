# High-level architecture

```mermaid
flowchart TD
    V[Public visitors] --> P[Public website - Cloudflare Workers]
    A[Authorized administrators] --> M[School management application - Cloudflare Workers]
    M <-->|Managed authentication| C[AWS Cognito]
    C --> E[Email MFA]
    M --> D[(Cloudflare D1 - student records and audit history)]
    M --> X[Protected CSV and Excel exports]
    S[Scheduled backup trigger] --> B[Encrypted backup process]
    D --> B
    B --> R[(Private Cloudflare R2)]
    R -.-> T[Isolated recovery verification]
```

The diagram is conceptual. Resource names, private URLs, network settings and recovery procedures are intentionally omitted.

## Design rationale

- Separate public delivery from restricted school administration to support independent releases.
- Use managed identity rather than an application password database.
- Store records in a persistent relational database and encrypted snapshots in private object storage.
- Require fresh authorization for sensitive exports.
- Host services and scheduled backups in the cloud without a local computer remaining online.

The production backup design uses cloud object storage, not an independently administered off-site backup service.
