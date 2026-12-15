# Task list

Order matters: do the first unchecked task. `/next-task` does that.
Format: `ID [repo] task — done when`. Mark `[x]` only after its check passes.
Tasks of a milestone are split further, if needed, when the milestone starts.

## M0 Foundations
- [x] T001 [org] Create private repos docs, infra, core-api, web, landlord-web, shared-ts — `gh repo list` shows six private repos
- [x] T002 [docs] Push plan, decisions, contribution and branch rules — files on main
- [x] T003 [infra] Docker Compose: PostgreSQL, PgBouncer, Redis, RabbitMQ, MinIO, Cerbos, Mailpit, Traefik — one command, all healthy
- [x] T004 [infra] Reusable CI: lint, types, tests, build, secret and dependency scan, image — used by a sample repo
- [x] T005 [core-api] Laravel skeleton with module folders, Pint, tests, health and readiness endpoints — CI green
- [x] T006 [shared-ts] API client, types, design tokens, published package — installable from web
- [x] T007 [web] React skeleton: routing, layout, theme, i18n, right-to-left, error states — builds, loads locally
- [x] T008 [landlord-web] Same skeleton for the landlord console — builds, loads locally
- [x] T009 [infra] Logs, metrics, traces, error tracking — a request is visible end to end

## M1 Tenancy and sign-in
- [x] T010 [docs] Data model and API design: central schema, tenant lifecycle, identity — approved
- [x] T011 [core-api] Central database: tenants, domains, users, memberships — migrations reversible
- [x] T012 [core-api] Database-per-tenant resolution for HTTP, queue, cache, files — isolation tests pass
- [x] T013 [core-api] Resumable provisioning job with seed data — a tenant is created and repaired on retry
- [x] T014 [core-api] Sign-in, refresh, logout, password reset, MFA, sessions and devices — tests pass
- [x] T015 [web] Sign-in, organisation switch, profile, devices — checked at mobile and desktop widths
- [x] T016 [infra] Migrate all tenant databases in deploy, with failure report — works on three tenants

## M2 Access control and audit
- [x] T017 [docs] Permission naming, data scopes, policy layout — approved
- [x] T018 [core-api] Permission registry, roles, assignments, system roles — matrix tests
- [x] T019 [core-api] Cerbos integration with query-plan filters and data scopes — list and single checks agree
- [x] T020 [core-api] Field masking, segregation of duties, temporary grants — tests pass
- [x] T021 [core-api] Append-only audit log and viewer API — cannot be updated or deleted
- [x] T022 [web] Users, roles, permission editor, "why denied", audit log — keyboard operable

## M3 Shared engines
- [x] T023 [core-api] Companies, locations, departments, settings, currency, timezone, language — tests
- [x] T024 [core-api] Files with tenant paths, virus scan, signed links — tests
- [x] T025 [core-api] Custom fields and form builder — validated on server
- [x] T026 [core-api] Approval engine: versioned pipelines, routes, delegation, escalation — tests
- [x] T027 [web] Data table, forms, approval inbox, pipeline designer — reused components
- [x] T028 [core-api] Outbox and event contracts — no event lost on broker outage
- [x] T029 [notification] Create repo; recipients, matrix, preferences, templates — consumes events
- [x] T030 [consumer] Create repo; email, push, SMS delivery, retries, dead letters — delivery status stored

## M4 Landlord and billing
- [x] T031 [core-api] Plans, features, limits, add-ons, entitlement check — limit enforced
- [x] T032 [core-api] Subscriptions, invoices, proration, grace, suspension, dunning — state tests
- [x] T033 [core-api] Payment gateway interface, SSLCommerz, bKash (sandbox) — webhook replay is safe
- [ ] T034 [core-api] Nagad and manual bank payment, reconciliation — report matches
- [ ] T035 [landlord-web] Dashboard, requests, organisations, detail, actions, impersonation — audited
- [ ] T036 [landlord-web] Plans, billing, partners, demos, master data, app versions — tests
- [ ] T037 [web] Sign-up, subscription, usage, invoices, pay — sandbox payment completes

## M5 Organisation, employees, attendance, devices
- [ ] T038 [core-api] Employees and profile sections with effective-dated history — tests
- [ ] T039 [web] Employee list, profile, org chart, import — checked in browser
- [ ] T041 [attendance] Create repo and schema; device management, adapter interface, CSV and REST routes — idempotent ingestion
- [ ] T042 [attendance] ZKTeco adapter — verified on a real device
- [ ] T043 [attendance] Hikvision adapter — verified on a real device
- [ ] T040 [attendance] Raw punches, tracking methods, live location with consent, daily calculation, policies, corrections — golden tests
- [ ] T073 [attendance] Shifts and roster, 00:01 UTC daily-row job and day-closing job — rerun changes nothing; timezone, night shift, holiday and leave cases pass
- [ ] T044 [edge-agent] Create repo; outbound-only agent for LAN devices — buffers when offline
- [ ] T045 [web] Attendance log, summary, corrections, device screens — checked in browser

## M6 Shifts, leave, requests
- [ ] T046 [attendance+core-api] Rotations and rest rules (attendance), holidays (core) with events between them — tests
- [ ] T047 [core-api] Leave policies and ledger with accrual, carry, encashment — ledger tests
- [ ] T048 [core-api] Requests on the approval engine, separation — tests
- [ ] T049 [web] Roster, leave, requests, calendar, my space, workspace — checked in browser
- [ ] T050 [core-api+web] Assets: types, lifecycle, assignment, receipt acknowledgement, requests, recovery, history — state tests

## M7 Payroll
- [ ] T051 [docs] Payroll design and Bangladesh rules signed off by an accountant — approved
- [ ] T074 [payroll] Create repo and schema; tenant resolution, access checks, employee copy, input APIs — isolation tests pass
- [ ] T052 [payroll] Components, structures, formulas, assignments — tests
- [ ] T053 [payroll] Pay schedules and deduction policies (tiers, fallback, sandwich, versions, simulate; see docs/reference/api-and-settings-reference.md) — golden cases per policy type
- [ ] T054 [payroll] Calculation engine with snapshot and explanation — golden cases
- [ ] T055 [payroll] Run lifecycle, exclusions, approval, lock, adjustments — state tests
- [ ] T056 [payroll] Bangladesh pack: tax, provident fund, gratuity, bonus — accountant cases pass
- [ ] T057 [payroll] Payslips, disbursement files, loans and advances, journal export — tests
- [ ] T058 [web] Salary setup, run wizard, review, payslips — checked in browser

## M8 Reporting
- [ ] T059 [report-service] Create repo; semantic layer and query builder with access filters — isolation tests
- [ ] T060 [web] Report Studio: library, builder, views, revisions, save and share — checked in browser
- [ ] T061 [report-service] HR and payroll datasets, templates, dashboards, schedules, background exports — sample reports shipped

## M9 Mobile
- [ ] T062 [mobile] Create repo; sign-in, biometrics, push — runs on Android and iOS
- [ ] T063 [mobile] Check in with geofence and selfie, offline queue — syncs once
- [ ] T064 [mobile] Leave, requests, approvals, payslips, profile — store builds

## M10 Launch hardening
- [ ] T065 [infra] Production and staging on Kubernetes, load balancer, WAF, autoscale — deploy and rollback
- [ ] T066 [infra] Backups, point-in-time and per-tenant restore — drill recorded
- [ ] T075 [infra] Separate database users for migrations and the running app — the app cannot alter the audit tables
- [ ] T067 [all] Load test and performance fixes — targets met
- [ ] T068 [all] Penetration test and fixes — no high findings open
- [ ] T069 [infra] On-premise installer and upgrade path — clean install works

## R2 (broken into tasks when R1 ships)
- [ ] T070 [docs] Finance requirements and design
- [ ] T071 [docs] CRM requirements and design
- [ ] T072 [docs] Recruitment, performance, training and remaining ERP core design
