# Features and technology stack

## Delivered and verified

- Bilingual public website, responsive layouts, theme switching, campus gallery and enquiry links.
- Two approved administrator accounts; student record creation, editing, listing and search.
- Protected CSV and XLSX downloads with fresh authentication.
- Audit history and record revision history.
- Scheduled encrypted snapshots and isolated restoration of synthetic records, revisions and audit events.
- Independent public frontend updates with post-deployment checks and rollback references.

| Technology | Role |
|---|---|
| HTML, CSS, JavaScript ES modules | Public and administrative interfaces |
| Cloudflare Workers | Serverless web delivery and application logic |
| Cloudflare D1 / SQLite | Relational persistence |
| Cloudflare R2 | Private encrypted backup storage |
| AWS Cognito | Managed identity and MFA |
| Node.js, esbuild | Local tooling and builds |
| Playwright | Browser-based verification |
| Git and GitHub | Version control and release history |

## Scope boundaries

Full Aadhaar storage and private document uploads are not presented as active features. Planned frontend enhancements are not counted as delivered unless verified. The 500+ record requirement is a design target, not actual usage or a production load-test result.
