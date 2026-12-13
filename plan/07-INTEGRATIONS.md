# Integrations

## Attendance devices
One adapter interface: register device, sync users, receive or fetch punches, report health.
| Vendor | Usual route (verify on a real device and licence before building) |
|---|---|
| ZKTeco | Device push over HTTP (ADMS); TCP pull through an edge agent for older models |
| Hikvision | ISAPI with event notification |
| Suprema | BioStar 2 server API |
| Dahua | HTTP API |
| Anviz | CrossChex API |
| Any other | CSV upload, REST push, or edge agent reading the vendor database |

- Order: ZKTeco, then Hikvision, then others by customer demand. "All devices" is reached through the generic routes.
- Devices inside a customer network need `coderstuff-edge-agent` (small installable service that only dials out).
- Punches are idempotent (device, user, time), buffered when offline, never overwritten.
- Fingerprint and face templates stay on the device. If a customer needs central copies: encrypted, with consent and a retention limit.

## Payments
Two separate money flows, never mixed:
1. **Landlord billing**: tenants pay the platform.
2. **Tenant collections**: a tenant's customers pay the tenant, with the tenant's own merchant keys (encrypted).

Plus **payouts**: salary disbursement by bank file or wallet.

One gateway interface: start, verify, webhook, refund, payout, reconcile.
| Stage | Gateways |
|---|---|
| R1 (Bangladesh) | SSLCommerz, bKash, Nagad, manual bank transfer |
| R2 | aamarPay, ShurjoPay, Stripe, PayPal |
| Later, by market | Adyen, Paddle, Razorpay, Telr, HyperPay, others |

Check merchant eligibility before promising a gateway: some (for example Stripe and PayPal) need a company registered in a supported country.

Rules: hosted checkout or tokens only (card numbers never touch our servers); signed webhooks verified and then confirmed by API; idempotency keys; daily reconciliation; every state change logged.

## Notifications
- Channels: in-app, web push, mobile push, email, SMS, WhatsApp.
- Matrix per event and recipient with priority; tenant defaults, user preferences, quiet hours.
- Flow: core writes an event to its outbox → RabbitMQ → notification service chooses recipients, channel and template → consumer delivers → delivery status stored.
- Retries with backoff, dead-letter queue, per-tenant limits, translated templates.

## Later connectors
Accounting software, Microsoft 365, Google Workspace, banks, e-commerce; public REST API with keys and webhooks.
