# Architecture

## Approaches considered
| Approach | Gain | Cost |
|---|---|---|
| One Laravel modular monolith | Simplest to build, test and run | Device, notification and report load share one deploy |
| **Modular core + a few services (chosen)** | Payroll and attendance release and scale alone; spiky work is isolated | Needs a broker, contracts and tracing |
| Full microservices per module | Independent teams per module | Distributed transactions across payroll and ledger; too costly for this budget |

A service is split out only when it has a different load shape, runtime need or security boundary.
Billing payments stay in the core because invoices, ledger and payments must commit together.
Payroll and attendance are separate services by owner decision (2026-12-13).

## Stack decisions
| Area | Choice | Why, over the alternative |
|---|---|---|
| Web | React, TypeScript, Vite, Tailwind, shadcn/ui, TanStack Table and Query | Flutter web draws to a canvas: weak for dense tables, text selection, accessibility and the hiring pool |
| Mobile | React Native with Expo | Shares types, API client, validation and tokens with web; one language. Flutter is strong too, but adds Dart and a second copy of all of that |
| Core API | Laravel (PHP) | Team already works in it |
| Services | NestJS (TypeScript) | Good for I/O-heavy consumers and device connections |
| Database | PostgreSQL: one per tenant plus central | Isolation, per-tenant restore, data residency |
| Cache, queues inside a service | Redis (Laravel Horizon, BullMQ) | |
| Events between services | RabbitMQ with a transactional outbox | Routing, retries and dead letters across PHP and Node. Kafka only if replay or volume demands it |
| Authorization | Cerbos policy engine (see 03) | One policy set for PHP and Node, with list filters |
| Files | S3-compatible storage (SeaweedFS on-premise) | Same code for cloud and on-premise |
| Search | PostgreSQL full text; OpenSearch only when measured need | |

Versions: take the latest stable (LTS where offered) on the day each repo is scaffolded, then pin.

## Repositories (all private, under `Codoco-Technologies-Ltd`)
| Repo | Stack | Owns | Created in |
|---|---|---|---|
| `coderstuff-docs` | Markdown | Plan, decisions, OpenAPI and event contracts | M0 |
| `coderstuff-infra` | Docker, Kubernetes, Terraform | Local stack, load balancer, gateway, monitoring, deploys, reusable CI | M0 |
| `coderstuff-core-api` | Laravel | Identity, tenancy, access, approvals, ERP, Finance, HR (employees, leave, holidays, assets), CRM, billing, payment adapters | M0 |
| `coderstuff-web` | React | Tenant application | M0 |
| `coderstuff-landlord-web` | React | Platform owner console (separate domain and sign-in) | M0 |
| `coderstuff-shared-ts` | TypeScript | API client, types, validation, design tokens (GitHub Packages) | M0 |
| `coderstuff-notification` | NestJS | Notification producer: who gets what, on which channel, templates, preferences | M3 |
| `coderstuff-consumer` | NestJS | Workers: deliver email, SMS, push; webhooks; imports and exports | M3 |
| `coderstuff-attendance` | NestJS | Devices and adapters, punches, live location, tracking methods, shifts and roster, daily attendance | M5 |
| `coderstuff-payroll` | NestJS | Salary setup, deduction policies, payroll runs, payslips, loans, disbursement files | M7 |
| `coderstuff-report-service` | NestJS | Report builder query engine, scheduled reports | M8 |
| `coderstuff-mobile` | React Native | Employee and manager app | M9 |
| `coderstuff-edge-agent` | Node | Outbound-only bridge to devices inside a customer network | M5 |

A repo is created when its first milestone starts, so none sits empty.

## Runtime
```
Clients (web, landlord, mobile)          Attendance devices, live location
          |                                      |
   CDN + WAF + load balancer (TLS)        load balancer
          |                                      |
     API gateway (routing, rate limit)   attendance service
       |          |            |                 |
   core-api   payroll   report-service           |
       |  \       |                              |
       |   outbox --> RabbitMQ <-----------------+
       |                |
       |        notification, consumer x N
       |
   PgBouncer --> PostgreSQL primary --> replica (reports)
   Redis (Sentinel)    Object storage    Cerbos (sidecar)
```
- Load balancer: cloud LB for SaaS; Traefik or HAProxy on-premise. Services are stateless, so they scale by replica.
- Local and single-node on-premise: Docker Compose. SaaS and large private cloud: Kubernetes with autoscaling.
- Tenant routing: subdomain or custom domain identifies the tenant; the token must match it.

## Service rules
- Each service owns its data. No service writes another's tables.
- Core, payroll and attendance each own one schema in the tenant database (`core`, `payroll`, `attendance`), with its own database user and migrations. One database keeps per-tenant restore consistent.
- The report service is the only cross-schema reader: read-only replica user, semantic layer only.
- A service gets another's data by API or event, never by querying its schema.
- Payroll stores a snapshot of every input when a run is calculated; it posts to Finance by event.
- The approval engine stays in the core; services request an approval and receive the result by event.
- In TypeScript, money uses a decimal type and travels as a string, never a JavaScript number.
- Every message and job carries `tenant_id`, `event_id`, `version`; consumers are idempotent.
- Contracts (OpenAPI, AsyncAPI) live in `coderstuff-docs` and are checked in CI for breaking changes.
- Services authenticate each other with short-lived signed tokens.

## Enterprise baseline (every repo)
- Security: TLS everywhere, encryption at rest, secrets manager, dependency and secret scanning, OWASP ASVS checks, rate limits, security headers.
- Reliability: health checks, graceful shutdown, retries with backoff, dead-letter queues, zero-downtime migrations.
- Backup: point-in-time recovery, per-tenant restore, restore drill every month. Targets to confirm: RPO 15 minutes, RTO 4 hours.
- Observability: OpenTelemetry traces, Prometheus metrics, Grafana, Loki logs, Sentry errors, alerts, tenant id on every signal.
- Delivery: trunk with short branches, pull request review, CI (lint, types, tests, build, scan), dev, staging, production.
- Quality: tests required for tenancy, permissions, money and payroll; load test before each release.

## GitHub limits to know
The organisation is on the Free plan. Private repos on Free have no enforced branch protection and limited CI minutes.
Upgrade to GitHub Team before the first shared code, and turn on required two-factor sign-in.
