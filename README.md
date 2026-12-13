# SRBPS — School Management Platform

**Live production project · December 2026 · AI-assisted development**

[![Live website](https://img.shields.io/badge/Website-Live-276749)](https://srbpsnaharpur.com)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers%20%7C%20D1%20%7C%20R2-F38020)
![AWS](https://img.shields.io/badge/AWS-Cognito-232F3E)

A bilingual public school website and restricted student-administration platform built for Smt. Raj Bala Public School, Naharpur, Haryana, India.

[Visit the live school website](https://srbpsnaharpur.com)

## The challenge

The school needed a professional online presence and a shared system for managing admissions and student records without relying on a locally running computer. Public information and private administrative workflows are separated.

## What was delivered

| Area | Capability |
|---|---|
| Public experience | Responsive website, Hindi/English content, light/dark themes, gallery and enquiry links |
| Administration | Two authorized administrators; student record creation, editing and search |
| Authentication | Managed sign-in with password and email MFA |
| Reporting | CSV and Excel exports with fresh authentication |
| Resilience | Scheduled encrypted backups and isolated recovery verification |
| Deployment | Independent public frontend releases and cloud-hosted administration |

## Production evidence

On 13 December 2026, the deployment workflow reported successful production activation, both administrator sign-ins, synthetic record checks, CSV/XLSX export verification, isolated restoration of sample records and audit history, and the first encrypted production snapshot. The public frontend release was verified separately.

The system was designed around a requirement of 500+ student records. This is a design target, not a claim of current enrollment, active users, or independently measured production capacity. Acceptance used synthetic data; actual usage statistics are not published.

## Technology stack

HTML, CSS, vanilla JavaScript (ES modules), Cloudflare Workers, D1 (SQLite), R2, AWS Cognito, Node.js build tooling, esbuild, Playwright and Git/GitHub.

## Explore the case study

- [System architecture](architecture/README.md)
- [Features and technology stack](FEATURES.md)
- [Security and privacy overview](SECURITY-OVERVIEW.md)
- [Engineering challenges and learnings](LEARNINGS.md)
- [Screenshot plan](screenshots/README.md)
- [Resume-ready description](RESUME.md)

## My role

Ishan — requirements definition, AI-assisted development and iteration, deployment coordination, hands-on troubleshooting, and production acceptance. AI coding tools assisted implementation and testing; this case study does not claim that every line was written manually.

## Repository scope

This is a documentation-only portfolio case study, not the production source repository. Private source code, student information, access credentials, recovery material and internal configuration are intentionally excluded. No demo administrator access is provided.
