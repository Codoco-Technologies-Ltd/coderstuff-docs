# Decisions

Add a row when a decision is made. Do not edit old rows; add a new one that replaces it.

| Date | Decision | Reason |
|---|---|---|
| 2026-12-13 | First market is Bangladesh | Sets payroll rules, payment gateways and language first |
| 2026-12-13 | Separate private repositories per application and service | Owner's choice |
| 2026-12-13 | Web: React and TypeScript. Mobile: React Native. Core API: Laravel. Services: NestJS | See plan/01-ARCHITECTURE.md |
| 2026-12-13 | PostgreSQL, one database per tenant plus a central one | Isolation and per-tenant restore |
| 2026-12-13 | Payroll and salary are their own NestJS service | Owner's choice |
| 2026-12-13 | Attendance, devices, live location, shifts and roster are one NestJS service | Devices and live location are managed apart from the core (owner); shifts follow because the daily job needs them |
| 2026-12-13 | Core, payroll and attendance each own a schema in the tenant database | No service writes another's data; one restore point |
| 2026-12-13 | Daily attendance job runs at 00:01 UTC and creates today and tomorrow | Every timezone has its row before the shift starts |
| 2026-12-13 | HRM includes Report Studio and Assets | Owner's choice |
| 2026-12-13 | Plan approved; first repositories created | |
| 2026-12-13 | SeaweedFS replaces MinIO for local and on-premise object storage | MinIO official images are no longer published; SeaweedFS is Apache-2.0 and speaks S3 |

## Visual design (2026-12-13)
Tenant and landlord consoles use the dark, orange-accent look in `design/dashboards.html` (from the owner's reference; design only).
Fonts: Space Grotesk, with Anek Bangla for Bangla. White text on the bright orange buttons is 3.6:1, below WCAG AA 4.5:1; the owner accepted this.

## Observability (2026-12-13)
OpenTelemetry to Grafana (Tempo, Loki, Prometheus); locally the `grafana/otel-lgtm` image. No Sentry for now: errors are read in Grafana.
Choose an error grouping and alerting tool, and scrub personal data from exception messages, before production.

## Access control (2026-12-13)
Approved in `design/T017-access-control.md`: nobody approves their own request, the company owner included; roles do not
inherit (a person holds several); built-in roles are read-only and can be copied; each service keeps its own Cerbos policies.
