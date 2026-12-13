# T017: Permissions, data scopes and policy layout

Status: **approved** (2026-12-13). Builds T018 to T022. Extends `../plan/03-ACCESS-CONTROL.md`.

## Goal
Each company decides who may do what, on which records, without us editing files for them. Lists, exports and reports
follow the same rule as opening one record.

## Your choices
All four approved.

| # | Chosen | Instead of |
|---|---|---|
| 1 | No one approves their own request, the company owner included | owner may approve their own |
| 2 | A person can hold several roles; roles do **not** inherit from each other | role inheritance (the plan mentions it) |
| 3 | The built-in roles are read-only; copy one to change it | companies edit the built-in roles |
| 4 | Policy files live in each service's repository | one folder in `coderstuff-infra` |

A one-person company cannot approve its own requests under choice 1. The approval engine (T026) has to say what happens
when nobody else can approve.

## Approach: where the rules live
| Approach | Gain | Cost |
|---|---|---|
| A policy file per company role | Everything is in Cerbos | Writing and loading files each time a company edits a role |
| Permissions checked in our code only, no Cerbos | Fewer parts | PHP and Node each write the scope and list-filter logic, and drift apart |
| **Roles in the database, rules in Cerbos (chosen)** | Companies edit freely; one set of rules for both languages | The app works out each request's reach before asking |

## Permission names
`module.resource.action`, lower case, words joined by `_`: `hrm.leave_request.approve`.

- `module.resource` is the Cerbos resource kind, the rest is the action.
- Common actions: `view` (one record and lists), `create`, `update`, `delete`, `approve` (also reject), `export`.
  A specific verb where none fits: `payroll.run.publish`.
- Sensitive fields are actions too: `hrm.employee.view_salary`, `update_salary`. T020 masks them.
- Each module declares its permissions in code, with a description and a `sensitive` flag. They are copied into every
  company's database on deploy. Nothing is typed by hand, and a removed permission is removed from roles.

## Data scopes
| Scope | Records about |
|---|---|
| `self` | me |
| `reports` | people who report to me, directly or through others |
| `team` | members of teams I lead |
| `department` | my department and the ones under it |
| `branch` | my branch |
| `company` | my legal company |
| `tenant` | everything |

- A scope belongs to **each permission inside a role**: a Manager views their own payslip (`self`) and approves leave
  for `reports`.
- An assignment can **name units** (branches, departments or companies). Permissions scoped `department` or wider then
  cover those units instead of the person's own: "HR for the Sylhet branch". `self`, `reports` and `team` are unaffected.
- Several roles add up. Only a business rule in a policy takes away.
- `reports`, `team`, `department`, `branch` and `company` find nothing until HR and company structure exist (T023 on).

## Who has what (tenant database, `core` schema)
| Table | Columns | Rule |
|---|---|---|
| `permissions` | key, module, description, sensitive | synced from code |
| `roles` | id, key, name, is_system | system roles are read-only |
| `role_permissions` | role_id, permission, scope | unique per role and permission |
| `role_assignments` | id, user_id, role_id, units, expires_at, reason, granted_by, created_at | expiry gives temporary access |

Delegation (acting for someone) gets its table in T020. Every change here goes to `core.audit_log`.

The **owner** has every permission at `tenant` scope through the Owner role, and the last owner cannot be removed.
Nobody can give a permission or a wider scope than they hold themselves.

## Built-in roles
| Role | Starts with |
|---|---|
| Owner | everything, company-wide |
| Admin | users, roles and settings; no salaries or payroll |
| HR | people, leave and attendance for the company; no payroll amounts |
| Payroll | payroll and salary fields |
| Accountant | finance; view payroll totals |
| Manager | view and approve for `reports` |
| Employee | own records and requests |
| Auditor | view and export everything, change nothing; meant to expire |

Each module adds its permissions to these roles when it is built. An update to a built-in role reaches every company;
copies are never changed.

## One check, step by step
1. Signed in, second step done where required (built).
2. The company's plan includes the module. Checked in the app, before permissions (billing milestone).
3. The app reads the person's unexpired assignments and builds the **reach** of the asked permission.
4. Cerbos applies `in_reach`, then the business rules. A deny wins. Anything not allowed is denied.

The app sends Cerbos:

| Principal attribute | Holds |
|---|---|
| `id`, `roles` | tenant user id; always `["member"]` |
| `action` | the one action the reach was built for; each allow rule names it |
| `own_ids` | my user and employee ids, plus those of anyone I act for |
| `reach.all` | true for `tenant` scope |
| `reach.person_ids` | ids from `self`, `reports`, `team` |
| `reach.department_ids`, `branch_ids`, `company_ids` | ids from the wider scopes |

Every record sends `person_id` (who it is about: employee id, or user id where there is no employee), `department_id`,
`branch_id`, `company_id`, with `null` where one does not apply, plus what its own rules read, such as `status`.

- **One record:** `CheckResources`. Creating is checked against the record about to be created.
- **Lists, exports, reports:** `PlanResources` returns a filter that becomes SQL. It returns "always denied" for no
  permission and "always allowed" for `tenant` scope. A filter the adapter cannot translate fails the request; it is
  never dropped.
- One request has one reach and names its action; the policy denies every other action. A screen that needs several
  buttons asks once per action.
- **Updates are checked twice:** the record as it is, and as it would be after the change. So an edit cannot move a
  record out of reach, to another person, or into a decided state.
- Fields that record a decision (such as `status`) are set only by their own action, such as `approve`, and only from
  the state that awaits it.
- What protects a record is written into the **allow** condition. A deny rule is skipped when an attribute is missing.
- "Why was this denied?" shows which step said no: permission, scope or a named rule.

`shortcut:` reach is sent as lists of ids. Past a few thousand ids in one filter, switch that scope to a join.

## Policy layout
```
core-api/policies/
  _shared/scope.yaml              the one in_reach rule
  hrm/leave_request.yaml          one file per resource
  hrm/leave_request_test.yaml     its tests, run in CI
```
Payroll and attendance keep theirs in their own repositories. A deploy puts the folders together for Cerbos; module
names keep them from clashing. How they share `scope.yaml` is settled with the first of those services.

A working sample is in `T017-policies/`. On 2026-12-13 its tests passed on Cerbos 0.58.0, and the list filters for
own records, reports plus a branch, everything and no permission came out as expected:

```
docker run --rm -v "$PWD/T017-policies:/policies:ro" ghcr.io/cerbos/cerbos:0.58.0 compile /policies
```

## Tests that block release
- One action's reach allows no other action. Nothing can be created or updated into an approved state.
- A permission matrix per module: every built-in role against every action.
- For each resource, the list filter and the single check agree on the same records.
- No role reaches another company. Nobody approves their own. Nobody grants more than they hold.
- An expired assignment stops working at once.

## Built in T018 (2026-12-13)
Roles, assignments and the registry. Ownership stays the membership flag, so the Owner role cannot be assigned or taken
away. Below company-wide, access can be given only within units the giver is limited to. Only the owner is required to use
two-step sign-in; whether role administrators must too is open.

## Built in T019 (2026-12-13)
`Access\Policy` in core-api checks records and filters lists, proved to agree. Where a **deny** rule reads a missing fact,
the list is stricter than the single check, never looser. `reports` and the organisation scopes wait for HR.

## Built in T020 (2026-12-13)
Duty rules in `policies/_shared/duties.yaml` (an approval needs `prepared_by`), `Access\Fields` for hidden and masked
fields, `core.delegations` with `/v1/delegations` (90 days at most). Temporary grants are assignment expiry (T018).
Not built: configurable pairs of roles one person may not hold together.

## Built in T021 (2026-12-13)
`GET /v1/audit` with `core.audit.view`; both audit logs refuse changes. Exports, approvals and views of sensitive fields
are recorded by the modules that add them, which also set `on_behalf_of` for borrowed access.

## Not in this design
Record sharing, field masking rules, delegation and segregation-of-duty pairs (T020), context rules such as office
network only, API keys, plan limits, platform staff roles.
