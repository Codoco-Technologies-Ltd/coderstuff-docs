# Tenancy, landlord and billing

## Model
```
Platform (landlord)
 └─ Partner (reseller, optional)
     └─ Tenant = one customer account = one PostgreSQL database
         └─ Company (legal entity: currency, country, tax ids)
             └─ Branch / office location (timezone, holidays, devices)
                 └─ Department ─ Team / Group ─ Employee
```
- Central database: tenants, domains, plans, subscriptions, invoices, payments, partners, landlord users, global master data, app versions.
- Tenant database: everything the customer owns, including its users and roles.
- A person in several tenants has one central login and a membership per tenant.

## Provisioning
Sign-up or manual add → verify email and phone → review (auto or manual) → create database → migrate → seed defaults (roles, leave types, salary components) → assign subdomain → invite owner → active.
Runs as a queued, resumable, idempotent job with a visible step log.

## Tenant states
`requested → on_review → trial → active → past_due → grace → suspended → cancelled → deleted`
- Grace length is set per plan. Suspended means read-only sign-in for the owner to pay and export.
- Delete only after export offer and retention period.

## Landlord features
- [ ] Dashboard: sign-ups by state, active tenants, revenue, add-ons, usage; day, week, month
- [ ] Trials and demos: start, expiry, extend
- [ ] Organisation requests: verify, approve, reject, comment, add manually
- [ ] Organisation list: search, filters, subscription and payment state, notes, activity history
- [ ] Actions: deactivate, reactivate, change subscription, rerun provisioning, sync, export, delete
- [ ] Impersonation: needs a reason, time-limited, banner shown, both identities audited, tenant can disallow
- [ ] Plans, features, limits, add-ons, coupons, trial rules
- [ ] Invoices, payments, refunds, dunning, tax, revenue recognition
- [ ] Partners: codes, referred organisations, commission and payout
- [ ] Master data: leave types, permission registry, device vendors and models, countries, currencies
- [ ] Contact messages and support tickets
- [ ] Mobile app versions with forced-update rule
- [ ] Fleet health: migration version per tenant, failed jobs, storage, queue lag
- [ ] Landlord users, roles, audit log, required MFA

Database connection details are never shown in any UI.

## Tenant administration
- [ ] Company profile, logo, branding, custom domain
- [ ] Multiple companies, branches, departments
- [ ] Subscription, usage against limits, invoices, pay, upgrade
- [ ] Login devices and sessions, force sign-out
- [ ] Security: MFA rule, password rule, IP allow list, SSO
- [ ] Localisation: language, timezone, currency, date format, week start, fiscal year
- [ ] Custom fields, form builder, company documents
- [ ] Data import and export

## Plans and entitlements
A plan is a set of features (on or off) and limits (employees, devices, storage, AI credit).
Add-ons raise a limit or turn a feature on. The entitlement check is part of authorization (see 03), cached per tenant and cleared on change.
Billing cycles: monthly, yearly. Proration on upgrade; downgrade at period end.

## Isolation tests (release blockers)
- A token of tenant A is rejected on tenant B's domain.
- Queued jobs, cache keys, files, events and reports carry and enforce the tenant.
- No query can run without a resolved tenant connection.
