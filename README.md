# BilloBerry

**Enterprise multi-tenant commerce, billing and workspace platform.**

BilloBerry helps Indian businesses run their entire operation — catalogues, storefronts,
GST invoicing, purchases, payroll and reporting — from one multi-tenant workspace.

## Highlights

- **Multi-tenant workspaces** — isolated data per business, OWNER / ADMIN / STAFF roles
- **Dynamic storefronts** — every tenant gets a branded subdomain storefront
- **GST-compliant invoicing** — PDF invoice generation, e-way bills, GST returns
- **Commerce & orders** — cart, checkout, Razorpay payments, order lifecycle
- **Payroll & HR** — employee collections, attendance, payslips

## Technology

| Layer | Stack |
|-------|-------|
| Backend | Java 17 · Spring Boot 4 · PostgreSQL 16 · Flyway |
| Frontend | React 19 · Vite 8 · Capacitor (Android) |
| Infrastructure | Docker · AWS ECS Fargate · ECR · Secrets Manager |
| CI/CD | GitHub Actions (OIDC, no stored AWS keys) |

## Repositories

| Repository | Purpose |
|-----------|---------|
| [`billoberry`](https://github.com/Billoberry/billoberry) | Main monorepo — API + UI + deployment |

## Project management

We plan work in [BilloBerry Product Development](https://github.com/orgs/Billoberry/projects/1)
with two-week sprints. Issues are the source of truth — every task, bug and feature
starts as a GitHub issue and flows through the sprint board.

## Contact

- Email: [iam.billo.sahu@gmail.com](mailto:iam.billo.sahu@gmail.com)
- Security: see [SECURITY.md](https://github.com/Billoberry/billoberry/blob/main/SECURITY.md)
