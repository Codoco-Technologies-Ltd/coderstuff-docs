# CoderStuff One: master plan

Status: **approved 2026-12-13**. Nothing is built yet.

## Goal
A multi-tenant ERP and business platform (SaaS, private cloud, on-premise, hybrid) for SMB to multinational.
First market: **Bangladesh**, built so other countries are added as country packs.
First thing to sell: **HRM, attendance and payroll**, on a platform that Finance, CRM and later modules reuse.

## Documents
| File | Contents |
|---|---|
| [01-ARCHITECTURE](01-ARCHITECTURE.md) | Repos, services, stack, infrastructure, security baseline |
| [02-TENANCY-AND-BILLING](02-TENANCY-AND-BILLING.md) | Landlord console, tenants, organisations, subscriptions |
| [03-ACCESS-CONTROL](03-ACCESS-CONTROL.md) | RBAC, ABAC, PBAC, record and field rules |
| [04-HRM](04-HRM.md) | HR, attendance, leave, shifts, approvals |
| [05-PAYROLL](05-PAYROLL.md) | Salary and payroll |
| [06-REPORTING](06-REPORTING.md) | Report builder, templates, dashboards |
| [07-INTEGRATIONS](07-INTEGRATIONS.md) | Attendance devices, payments, notifications |
| [08-ROADMAP](08-ROADMAP.md) | Milestones and the full catalogue by phase |
| [Task list](../tasks/TASKS.md) | Ordered tasks; run `/next-task` |
| [Reference study](../reference/reference-app-study.md) | What the two reference apps do |
| [API and settings reference](../reference/api-and-settings-reference.md) | Their endpoints, fields and logic, with the limits of what could be learned |

## Principles
1. Tenant isolation and authorization are built first and tested hardest.
2. One engine each for approvals, access, notifications, files, custom fields, reports. Modules use them, never copy them.
3. Country differences (tax, leave law, currency, payment, language) are configuration or a country pack, not `if` statements.
4. Money and audit records are append-only.
5. Every screen: loading, empty, error, no-permission, success; accessible; light and dark; translatable and right-to-left.
6. A module is finished only with tests, security review, documentation and monitoring.

## Scope by release
| Release | Contents |
|---|---|
| R1 (first sale) | Platform, landlord and billing, organisation, employees, attendance and devices, leave, shifts, approvals, payroll, reports, mobile |
| R2 (completes catalogue phase 1) | Finance, CRM, remaining ERP core and HR (recruitment, performance, training) |
| R3 onwards | Catalogue phases 2 to 6 |

## Assumptions to confirm
- Bangladesh tax, provident fund, gratuity and labour law rules are confirmed by an accountant or lawyer before payroll ships.
- Production hosting provider is not chosen; the design runs on any.
- Name of repos: `coderstuff-*`.
- Team size and dates are not set, so the roadmap gives order, not dates.
