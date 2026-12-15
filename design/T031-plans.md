# T031: plans, features, limits, add-ons

Central database only (landlord data). Screens and prices come later (T036, T032).

## Model
- `entitlements`: the catalogue. A key is a `feature` (on or off) or a `limit` (a count, with a unit).
- `plans` + `plan_entitlements`: a feature is on when its row exists. A limit row with no value is unlimited; a limit
  with no row is zero. The database checks that a feature has no number and a limit is not named as a feature.
- `add_ons` + `tenant_add_ons`: turn a feature on, or raise a limit by `amount` for each one bought. Unlimited stays
  unlimited.
- `tenants.plan_id`: a company with no plan is allowed nothing (closed by default). T032 owns subscriptions,
  periods and proration and will set it.

## Check
`Core\Billing\Entitlements` (`allows`, `limit`, `fits`) answers inside a company, from the company's cache for ten
minutes. `assignPlan` and `setAddOn` clear it; anything else that edits plans or add-ons must call `forget`.
Step 2 of a request is `Entitled::class.':forms'` on a route group (403 `not_entitled`). `GET /v1/entitlements`
lists features and limits for screens.

## Enforced now
- Feature `forms`: all `/v1/forms` routes.
- Limit `storage_mb`: file upload. Checked in the upload's transaction under an advisory lock, so two uploads cannot both
  take the last space; the stored object is removed when refused (403 `limit_reached`).
- Catalogued, not yet enforced: `users`, `employees`, `devices` (T038, T041), `ai_credit`.

## Seed
Plan `standard` (forms, 5120 MB, 50 users, 50 employees, 5 devices). `tenant:create --plan=standard`.
