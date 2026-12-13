# T010: Tenancy and identity design

Status: **approved** (2026-12-13). Builds T011 to T015.

## Goal
A company signs up, gets its own database and address, and its people sign in safely with an email, phone number or
employee ID. One company can never see or affect another.

Not in this design: roles and permissions (T017), plans and invoices (billing tasks), employee records (HR), SSO, API keys.

## Your choices
- Sign in with **email, phone or employee ID**, plus password.
- Second step: **authenticator app** with backup codes. Required for company owners and platform staff, optional for others.

## Approaches

### Where accounts live
| Approach | Gain | Cost |
|---|---|---|
| Separate accounts in each company's database | Strongest isolation, simplest | No company switching; a person in two companies has two passwords; sign-in code runs per database |
| One global account per person | Company switching | A company that creates or resets accounts could take over a person who also works elsewhere |
| **One central account, "managed" until the person owns it (chosen)** | Switching, and no takeover path | One extra rule to enforce and test |

### Tokens
| Approach | Gain | Cost |
|---|---|---|
| Laravel Sanctum opaque tokens | Simple, revoked at once | Payroll and attendance services must ask the core on every request |
| Laravel Passport (full OAuth 2) | Ready for third-party apps | Much more than first-party apps need today |
| **Short signed access token plus rotating refresh token (chosen)** | Services verify locally; sessions stay revocable | Needs the sign-out list below |

## The ownership rule
- An account created by a company for its staff is **managed** by that company (`managed_by_tenant_id`).
- While managed, that company's HR may reset its password.
- When the person verifies an email or phone, the account becomes **personal**: no company can reset or change its
  credentials, only remove the membership.
- Verifying is a 6-digit code typed **inside the signed-in session**, never a clickable link, and then a new password is
  chosen and other sessions end. So whoever typed in the address cannot keep control of the account.
- Inviting an email or phone that already belongs to a verified account sends an invitation; accepting it requires
  signing in to that account. It never changes the account. Only personal accounts can belong to a second company.

## Sign-in
Sign-in always happens at a company address (`acme.<domain>`), so the company is known first.
The identifier is matched only among that company's members:

- contains `@`: email
- starts with `+` or is a local mobile number: phone, stored as E.164 (`+8801…`)
- otherwise: employee ID

Within one company an identifier belongs to one member, whether it is verified or only typed in by the company.
Employee IDs may not look like a phone number or contain `@`, so one value can never match two people.
Wrong identifier and wrong password give the same answer in the same time.

```
identifier + password ──► (MFA on?) ──► 6-digit app code or backup code ──► access token + refresh token
```

| | Access token | Refresh token |
|---|---|---|
| Form | signed JWT (`sub`, `tid`, `sid`, `aud`), public keys at `/.well-known/jwks.json` | random string, stored only as a hash |
| Life | 15 minutes | 30 days, replaced on every use |
| Web | memory | `HttpOnly`, `Secure`, `SameSite=Strict` cookie on the company host |
| Mobile | memory | device secure storage |

- Using an old refresh token again revokes the whole session (stolen token).
- Sign-out, suspension and password change put the session ID on a Redis list that every service checks, so access ends
  at once, not after 15 minutes.
- The token's `tid` must equal the company of the host. A token from company A is refused on company B.
- The cookie has no `Domain`, so it is sent only to its own host. Company addresses are the same *site*, so cookie
  endpoints also refuse any `Origin` other than their own.
- Switching company opens the other address and signs in there; sessions are not shared between companies.

### Password reset
| Account | Way back in |
|---|---|
| Verified email | link by email |
| Verified phone | code by SMS, **once an SMS gateway exists** (notification milestone) |
| Managed (phone or ID only) | HR issues a one-time password, shown once, expiring in 24 hours, changed at first sign-in |

Until the SMS gateway exists, phones cannot be verified: a company owner signs up with **email**, and staff with only a
phone or ID stay managed.

Platform staff are a separate table, on the console's own domain, and can never sign in to a company address.

## Built in T014 (2026-12-13)
Signing out and suspension are enforced by checking the session row on every request; the Redis sign-out list comes
when another service verifies tokens. Still to build: platform console sign-in, member management, one-time passwords
from HR, the email verification code and the sign-up API.

## Tenant lifecycle
```
requested → on_review → trial → active → past_due → grace → suspended → cancelled → deleted
                 └→ rejected
```
| From | To | Who or what |
|---|---|---|
| requested | on_review | email or phone of the owner verified |
| on_review | trial / rejected | platform staff, or automatic if enabled; provisioning starts on approval |
| trial | active / suspended | first payment / trial end |
| active | past_due → grace → suspended | billing, by the plan's dates |
| past_due, grace, suspended | active | payment |
| any live state | cancelled | owner or platform staff |
| cancelled | deleted | after export offer and retention period |

Every change is written to an append-only history. `suspended`: only the owner signs in, to pay and export.

## Provisioning
A queued job, one row per step, safe to run again from the failed step:
`create database → create database users → migrate → seed defaults → create owner → assign address → mark ready`.
Each step checks whether it is already done. The company is usable only after the last step.
The database name is generated (`t_<id>`), never taken from user input.
The database-users step is added with the payroll and attendance services (decided 2026-12-13 while building T013).

## Finding the company (every request)
`Host` header → `domains` table (cached) → tenant → database connection, set in one place.
No header, query or body value can choose the database. Jobs carry `tenant_id`; cache keys and file paths are prefixed with it.

## Central database
UUID v7 keys, `timestamptz` in UTC, constraints in the database.

| Table | Columns | Constraints |
|---|---|---|
| `tenants` | id, slug, name, state, country_code, currency_code, timezone, locale, database_server, database_name, trial_ends_at, created_at | slug and database_name unique; state in the list above; reserved slugs refused |
| `domains` | id, tenant_id, host, kind (subdomain, custom), verified_at, is_primary | host unique (case-insensitive); one primary per tenant |
| `tenant_state_changes` | id, tenant_id, from_state, to_state, actor_type, actor_id, reason, created_at | append-only |
| `provisioning_runs` / `provisioning_steps` | tenant_id, status, attempt / run_id, name, status, error, started_at, finished_at | one running run per tenant |
| `accounts` | id, name, email, email_verified_at, phone, phone_verified_at, password_hash, managed_by_tenant_id, must_change_password, locked_until, created_at | email and phone unique **among verified values** |
| `memberships` | id, tenant_id, account_id, login_email, login_phone, employee_code, status (invited, active, suspended, removed), is_owner | unique per tenant: account_id, login_email, login_phone, employee_code (case-insensitive) |
| `mfa_factors` | id, account_id or landlord_user_id, secret (encrypted), confirmed_at, last_used_step | a code works once |
| `recovery_codes` | id, factor_id, code_hash, used_at | |
| `one_time_tokens` | id, purpose (verify, reset, invite), account_id, tenant_id, token_hash, expires_at, attempts, used_at | single use, attempt limit |
| `sessions` | id, account_id or landlord_user_id, tenant_id, device_name, user_agent, ip, created_at, last_seen_at, expires_at, revoked_at | exactly one owner column set |
| `refresh_tokens` | id, session_id, token_hash, used_at, expires_at | token_hash unique |
| `landlord_users` | id, name, email, password_hash, status | email unique |
| `audit_log` | id, actor, on_behalf_of, action, tenant_id, target, before, after, ip, created_at | append-only: no update or delete grant |

## Tenant database (`core` schema), first slice
| Table | Columns |
|---|---|
| `users` | id, account_id (unique), name, locale, timezone, status, created_at |
| `audit_log` | as central, for actions inside the company |

Passwords, MFA secrets and sessions exist only in the central database. Roles arrive with T017, employees with HR.

## API (`/v1`, JSON)
Errors are `{ "message", "code", "errors": { field: [..] } }`, the shape the shared client already reads.

**Public (platform address)**
| Method and path | Body → result |
|---|---|
| POST `/signups` | company_name, slug, country_code, owner name, email, optional phone, password → 202 |
| POST `/signups/verify` | emailed code and the password → state `on_review` |
| GET `/slugs/{slug}` | → available or not |

**Company address**
| Method and path | Does |
|---|---|
| POST `/auth/login` | identifier, password, device_name → tokens, or `mfa_required` with a short challenge |
| POST `/auth/mfa` | challenge, code → tokens |
| POST `/auth/refresh`, `/auth/logout` | rotate, end session |
| POST `/auth/password/forgot`, `/auth/password/reset` | always 202 on forgot |
| POST `/auth/password/change` | current, new; ends other sessions |
| GET `/me`, `/me/companies` | account, membership, company; the other companies and their addresses |
| GET `/me/sessions`, DELETE `/me/sessions/{id}`, DELETE `/me/sessions` | devices |
| POST `/me/mfa`, `/me/mfa/confirm`, DELETE `/me/mfa` | set up, confirm with a code, remove (needs password) |
| POST `/me/verify-email` (and `/confirm`) | send, then confirm a code; makes the account personal. Phone later |
| GET/POST `/members`, PATCH `/members/{id}` | list, create or invite, suspend, remove |
| POST `/members/{id}/reset-password` | managed accounts only; returns the one-time password once |
| POST `/invitations/accept` | token; a new person sets a password, an existing account signs in |

**Platform console address**
| Method and path | Does |
|---|---|
| POST `/auth/login`, `/auth/mfa` | platform staff only; MFA required |
| GET `/signups`, POST `/signups/{id}/approve` or `/reject` | review |
| GET `/tenants`, `/tenants/{id}` | never returns database connection details |
| POST `/tenants/{id}/suspend`, `/reactivate`, `/cancel` | reason required |
| POST `/tenants/{id}/provisioning/retry` | rerun from the failed step |

Impersonation is designed with its own task.

## Safeguards
- Argon2id password hashes; minimum 10 characters; known-breached passwords refused.
- Limits per identifier and per IP on sign-in, codes and sign-up; growing delay, then a temporary lock.
- Secrets, tokens and codes are never logged; identifiers are masked in logs.
- Member management requires the owner until roles exist (T017).

## Tests that block release
- A token or cookie of company A is refused on company B, in the API, queue, cache and files.
- HR cannot reset or change a personal account, or any account of another company.
- Reused refresh token ends the session; signed-out and suspended users are refused at once.
- Same response for unknown identifier and wrong password; limits apply.
- Provisioning interrupted at every step finishes on retry, without duplicates.
