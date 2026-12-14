![SRBPS School Management Platform · Full-stack case study](assets/cover.svg)

# Admissions at Smt. Raj Bala Public School

[**Visit the school website**](https://srbpsnaharpur.com/) · [Engineering decisions](docs/engineering.md) · [Screenshot placeholders](screenshots/README.md) · [Résumé summary](docs/resume.md)

![JavaScript ES modules](assets/javascript.svg)
![Cloudflare Workers](assets/workers.svg)
![D1 SQLite](assets/d1.svg)
![R2 object storage](assets/r2.svg)
![Amazon Cognito and SES](assets/aws.svg)
![Playwright](assets/playwright.svg)

I built a bilingual website and private admissions portal for a school in Naharpur, Haryana. Parents can enquire from a phone. School staff can find a record, correct it and print the updated form without retyping the same details.

**My role** · AI-assisted full-stack development, interface design, cloud integration and testing.

**Delivery** · Deployed for one school with two administrator accounts. The public website is open to visitors. Student records are private.

## From enquiry to office paperwork

| Workflow | What the platform supports |
| --- | --- |
| Family enquiries | Browse school information in English or Hindi, switch themes, explore the gallery and start an admission enquiry from a phone. |
| Admission register | Create and edit admissions, search by name or admission number, filter by class and reopen a saved record. |
| Print and reporting | Print an A4 admission form or save it as a PDF. Download CSV and Excel reports after fresh verification. |
| Administration | Work from separate accounts against the same records, review activity and check backup status. |

The public enquiry action starts a conversation with the school. Only an authorized administrator can create an admission. Photo and document uploads remain disabled in this release.

## System architecture

```mermaid
flowchart TB
    F["Families"] --> W["Public website<br/>Cloudflare Workers"]
    W --> E["Admission enquiry"]
    A["School administrators"] --> P["Private portal"]
    P <-->|Sign-in| I["Amazon Cognito + SES"]
    P --> S["Admissions service<br/>Cloudflare Workers"]
    S --> D[("Cloudflare D1")]
    T["Daily backup job"] -->|Reads records| D
    T -->|Encrypted copies| R[("Private R2 storage")]

    classDef people fill:#f8f5ee,stroke:#b89a61,color:#193c32
    classDef service fill:#193c32,stroke:#78a891,color:#ffffff
    classDef data fill:#263747,stroke:#8ea5ba,color:#ffffff
    classDef external fill:#f5ead1,stroke:#ae8847,color:#43361f
    class F,A people
    class W,S,T,P service
    class D,R data
    class I,E external
```

The website and staff portal share a domain. The admissions service checks access before reading or changing records. Scheduled backups run in the cloud even when both administrators are offline.

| Layer | Technology and purpose |
| --- | --- |
| Interface | Semantic HTML, CSS, JavaScript ES modules and browser animation APIs for responsive layouts, bilingual content and reduced motion. |
| Application | Cloudflare Workers handle requests and scheduled jobs. Amazon Cognito manages sign-in and Amazon SES delivers email challenges. |
| Data | Cloudflare D1 provides relational storage with parameterized SQL. Private Cloudflare R2 stores encrypted backup objects. |
| Reports | Print-specific CSS formats A4 pages. A browser Web Worker prepares CSV and XLSX files away from the main interface thread. |
| Build and test | Node.js, esbuild, Miniflare and Playwright support builds, local simulation and browser checks. |

## What was verified

| Evidence | Result | Scope |
| --- | --- | --- |
| School rollout | Both administrators completed password and email-code sign-in. The portal and daily encrypted backups went live. | Confirmed during rollout |
| Admissions trial | Two synthetic records passed create, read, update and search checks. CSV and XLSX downloads were confirmed after fresh verification. | Staging |
| Recovery exercises | Encrypted backup and isolated restoration succeeded with **500** and **5,000** synthetic records. | Local test environment |
| Print checks | **32** generated outputs used A4 page dimensions. | Local browser checks |

**Capacity and usage.** The design target was about 500 records initially, with room to grow toward 5,000. The larger local exercise included 15,000 record revisions. Production enrolment, traffic and concurrent usage are undisclosed. The tests do not establish a production throughput guarantee.

## Security and privacy

- Separate administrator accounts use password and email verification. The server checks permissions and session validity on protected actions.
- The application encrypts sensitive record content and records administrative activity. Fresh verification protects bulk exports.
- Recovery checks validate restored records in isolation and exclude active login sessions.
- This repository contains original documentation and illustrations only. The production implementation and school data remain private.

## Three engineering lessons

**An edit can go stale.** If two people open the same admission, a later save could overwrite a correction. Version checks let the second editor reload the current record.

**A download can look right and still be wrong.** I checked spreadsheet contents with Hindi text, punctuation and formula-like values, then parsed the generated files to verify the rows.

**A completed backup is only the first check.** I restored synthetic data separately and compared the recovered records with the expected dataset.

[Read the engineering notes →](docs/engineering.md)
