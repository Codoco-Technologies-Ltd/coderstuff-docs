# Roadmap

Each milestone ends with: working demo, tests passing, security check, docs updated.

| # | Milestone | Done when | Release |
|---|---|---|---|
| M0 | Foundations | Every first repo builds in CI; one command starts the local stack | R1 |
| M1 | Tenancy and sign-in | A sign-up creates an isolated tenant and its owner signs in | R1 |
| M2 | Access control and audit | Roles, scopes and policies enforced and tested | R1 |
| M3 | Shared engines | Approvals, notifications, files, custom fields, localisation | R1 |
| M4 | Landlord and billing | A tenant subscribes and pays; landlord manages it | R1 |
| M5 | Organisation, employees, attendance, devices | A ZKTeco punch appears in the daily log | R1 |
| M6 | Shifts, leave, requests | Leave approved through a pipeline updates the ledger | R1 |
| M7 | Payroll | A month is run, approved, paid and explained line by line | R1 |
| M8 | Reporting | A user builds, saves, shares and schedules a report | R1 |
| M9 | Mobile | Check in, apply leave, approve, view payslip | R1 |
| M10 | Launch hardening | Load test, penetration test, restore drill, on-premise install | R1 |
| M11 | Finance | Ledger, payables, receivables, bank reconciliation, statements | R2 |
| M12 | CRM | Lead to opportunity to customer | R2 |
| M13 | ERP core and HR rest | Catalogue phase 1 complete | R2 |

## Catalogue by phase
Full feature names are in [feature-catalogue.txt](../feature-catalogue.txt). Every division is placed once.

| Phase | Divisions | Start condition |
|---|---|---|
| 1 | 01 ERP, 02 Finance, 03 People, 04 CRM; commercial (billing); mobile | Now |
| 2 | 05 Sales, 07 Supply, 08 Inventory, 09 Manufacturing, 10 Projects, 12 Assets (full) | R2 live with paying tenants |
| 3 | 13 Intelligence, 16 Data, 19 Global, 21 Connect | Phase 2 data exists |
| 4 | 14 AI, 15 Automation | Audit, approval and usage metering proven |
| 5 | 17 Security (advanced), 18 Governance, 24 Executive, Digital Twin | Data from several modules |
| 6 | 22 Cloud (multi-region), 23 Marketplace, industry editions, B2B network | Stable public API |
| As demand | 06 Marketing, 11 Service, 20 Workspace, innovation items | Customer requests |

The basics of security (17) and cloud (22) are part of M0 to M2, not deferred.
Phases 2 to 6 each get their own requirements and design before any task is written.
