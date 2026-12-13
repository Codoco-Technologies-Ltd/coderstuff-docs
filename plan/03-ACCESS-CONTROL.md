# Access control

## A request is allowed only if all pass
1. **Authenticated**: valid token for this tenant, MFA where required.
2. **Entitled**: the tenant's plan includes the feature.
3. **Permitted**: a role grants `module.resource.action`.
4. **Policy**: attribute and context conditions hold.
5. **In scope**: the record falls inside the user's data scope.
Default is deny. An explicit deny wins.

## Kinds of control
| Kind | Meaning | Example |
|---|---|---|
| RBAC | Roles carry permissions; a person can hold several | HR manager approves leave |
| ABAC | Attributes of user, record, context | Only own branch; only amounts below a limit |
| PBAC | Versioned, tested policy files | Payroll locked after approval |
| ReBAC (relationship) | Org chart and ownership | Line manager sees direct and indirect reports |
| Data scope | self, reports, team, department, branch, company, tenant | Team lead sees team attendance |
| Field level | Hide, mask or read-only | Salary, bank account, national id |
| Record ACL | Share one record with a person or group | A report, a document, a CRM account |
| Segregation of duties | Conflicting actions blocked | Preparer cannot approve own payroll or request |
| Temporary access | Expiring grant with reason | Auditor for two weeks |
| Delegation | Act for someone, both recorded | Manager on leave |
| Context | IP range, device, time, location | Payroll approval only from office network |
| API access | Scoped keys and OAuth clients | A device or integration gets only its scope |

## How it is built
- Roles, permissions, assignments and scopes live in the tenant database and are editable by the tenant.
- Cerbos evaluates policies for Laravel and NestJS. Its query plan becomes SQL filters, so lists, exports and reports apply the same rules as single records.
- Permissions are declared in code per module and synced to the registry; no hand-typed route lists.
- System roles (Owner, Admin, HR, Payroll, Accountant, Manager, Employee, Auditor) are copied per tenant and can be cloned.
- The UI hides what is not allowed; the server still checks every request.
- "Why was this allowed or denied?" screen for administrators.

## Audit
Append-only log of sign-ins, permission changes, approvals, exports, impersonation and views of sensitive fields: who, on behalf of whom, what, before and after, when, from where.

## Tests required
A permission matrix test per module: every role against every action, plus cross-tenant and cross-scope attempts.
