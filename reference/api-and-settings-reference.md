# Reference apps: API and settings contract (2026-12-13)

Study notes from the TheVortexBytz tenant app and the Rysenova landlord app, read-only. No data, tokens or personal details are recorded. It is a source of requirements, not a contract to copy.

## How this was learned, and its limits

| Item | Source | Confidence |
|---|---|---|
| Endpoints and verbs | Client service code | High |
| GET response shapes | Live GET calls, field names and types only | High; empty lists have unknown item shape |
| Request fields and validation | Client form schemas and payload builders | Medium: never seen on the wire |
| POST/PUT/DELETE responses | Not observed (nothing was saved) | Unknown |
| Calculation logic (payroll, deduction, leave, tax) | Server side, not visible | Unknown; we design our own |

Empty on the demo tenant, so shape unknown: salary structures, devices, device locations, forms, holiday groups, asset types, leave policies, payrolls, exclusions.

## Common conventions

- Envelope: `{success, message, payload, timestamp, meta?}`; `meta = {total, current_page, last_page, per_page}`.
- List query: `page, limit, filters (JSON), sorts (JSON)`, some add `session_id` or `type`.
- Errors (leave module): `payload = {code, errors: {field: ...}, details}` with codes such as `LEAVE_POLICY_CONFLICT`, `REST_STAFFING_SHORTFALL`.
- Headers: bearer token, `deviceid`, `baseurl` (tenant resolution).
- Bulk delete: `PUT x/batch-remove` or `DELETE x/remove-batch` with `{ids}`. Status: `PUT x/status/:id` or `x/active-status/:id`.
- Dropdowns: `x/active-list`. Membership: `x/member-list|assign-member-list|unassign-member-list/:id`, `PUT x/assign-member/:id`.

Field notation: `*` = required.

## System setup

| Endpoint | Purpose |
|---|---|
| GET `system-settings/show` | All settings in one object |
| GET `system-setting-options` | timezones, date/time formats, currencies, symbol placement, languages, file/image types, attendance statuses and types, currency adjustment, adjustment policies, days, limits |
| POST `system-settings/company-info` | name*, title*, email*, phone*, country_phone_code, website_url, contact_person, logo, favicon, office_location_id* |
| POST `system-settings/company-address` | address_line_1*, address_line_2, city*, state, country*, postal_code* (4-10) |
| POST `system-settings/system-config/:section` | language*, timezone*, data_limit*, date_format*, time_format*, currency_type*, currency_precision*, currency_symbol_placement*, currency_separator*, currency_adjustment_method, attendance_pull_start_date*, file_size*, image_size*, is_location_enabled |
| POST `system-settings/employment-config` | employment configuration |
| GET/POST `system-settings/employee-creation-settings` | email_is_required, email_use_for_login, phone_number_is_required, phone_number_use_for_login, employee_id_generated_type, employee_id_is_required, employee_id_prefix, employee_id_starting_number, manual_employee_id_format, employee_id_use_for_login |
| GET/PUT `system-settings/notification-matrix?module&recipient_context` | Event x channel matrix. Update: `{expected_org_policy_revision, recipient_context, module, changes}` (optimistic concurrency) |
| GET `system-config/setup-task` | Onboarding checklist state |

Other stored settings: working_day, working_day_calculation_type, salary_structure_type[], default_weekend_day, week_start_day, token_lifetime, currency_counting, table style options.

## Login, devices, sessions

- `POST login {user_name*, password*}`, `GET logout`, `GET user-info`, `GET determine-login-privileges`.
- `POST forgot-password`, `PUT password-reset/:token`, `GET verify-email/:token?type`, `PUT users/password-reset` (current_password*, new_password* min 8, confirm_password*).
- GET `sessions-devices/employee-login-devices`: employee rows plus `device_login` count.
- `sessions-devices/employee/:id/login-devices[/:deviceId]`, `.../sign-out-all`; own sessions: `user-sessions`, `user-sessions/sign-out-all`.

## Access control

- `roles` CRUD: `{name, short_name, slug, is_active}`, `is_system_generated` roles protected.
- GET `roles/role-permission-list/:id`: permissions grouped by module, a tree `{name, slug, method, action, code, permitted, children[]}`.
- PUT `roles/role-permissions/assign-revoke` `{role_id, assigned[], removed[]}`; per user: `users/user-permissions/assign-revoke`, `users/user-roles/assign-revoke`.

## HR management setup

| Resource | Fields |
|---|---|
| divisions | name*, is_active* |
| departments | name*, division_id*, is_active*; returns line_manager, member count |
| designations | name*, is_active*, grade_id, department_id |
| grades | name*, min_salary*, max_salary* (>= min), is_active* |
| teams | name*, department_id*, manager_id |
| groups | name*, is_active*, role_ids, manager_id |
| employment-types | name, short_name, has_start_date, has_end_date, has_confirmation_date, has_close_date (these switch which dates an employee must give) |
| educational-qualification-settings | name*, minimum_passing_year, is_active* |
| financial-sessions | name*, current_session_id*, override_reason; closed status and copy-data |
| office-locations | name*, email, phone, currency_type, timezone, salary_structure_type, address, lat/lon |

Shape note: every org unit supports list, active-list, CRUD, batch-remove and member management.

## Approval pipeline

- `approval-policies` CRUD: `{type (Leave, Attendance, ...), name*, short_name, is_active, session, approvers[]}`.
- Approver: `{approver_type, sequence_order, group_id, parent_id, is_active}`; UI types: line manager, supervisor, department head.
- `approval-delegations`: delegator_employee_id, delegate_employee_id*, scope*, department_ids, valid_from*, valid_until*, reason*.
- Leave routing rules: leave_type_id*, employee_id*, employment_type_id, grade_id, department_id, designation_id, group_id, min_days, max_days, approval_policy_id, fallback_group_id, priority*, effective_from/to, remarks.

## Leave

- `leave-types`: name*, short_name* (1-6), applicable_gender_type*, is_active*.
- `leave-settings` (per session and leave type): days_per_year*, minimum_service_months*, max_spent_together*, max_paid_time_off*, max_non_paid_time_off*, leave_calculation_type, starting/remaining_balance_type, limited_carry_forwarded_days, has_attachment, is_required_attachment, is_required_out_of_office_confirmation, is_required_responsible_person, max_responsible_person, is_active; also batch-remove, active-status, check-leave-eligibility.
- Versioned policies: `leave-policies`, `leave-policy-versions` (publish, clone, simulate), `leave-policy-assignments` (resolve per employee); ledger statements; earning preview/activate. Published versions are immutable.
- `leave-rest-staffing-rules`: department_id*, division_id*, enforcement* (BLOCK or WARN), effective_from/to; returns min_on_duty vs would_be_on_duty, override needs a reason.
- Application: leave type, start_date*, end_date*, is_half_day*, half_day_options, start/end time, responsible person, files, out-of-office flag, quote_token with quoted charge/available days (server quotes before submit).
- Holidays: name*, short_name, description, start_date*, end_date*, for_all*, departments, holiday_groups, is_active*. Holiday groups: name*, is_active* plus members.

## Attendance setup

| Resource | Fields |
|---|---|
| shifts | name*, short_name, start_time*, end_time*, color*, office_location_id*, break_policy_ids, overtime_policy, check_in_no_earlier/allow_delay/no_later_than_minutes, check_out_no_earlier/allow_early/no_later_than_minutes, flexible_time, allow_auto_checkout, is_active* |
| break-policies | name*, timing_rules*, start_time, end_time, break_start_delay_minutes, max_break_duration_minutes, allow_multiple_break(+_limit), is_break_included_in_shift, is_active |
| overtime-policies | name*, type* (before or after shift), min/max_overtime_duration_minutes (max 1380), before_shift_start_minutes, after_shift_end_minutes, overtime_recording_interval_minutes, working_day* (1-31), total_working_hour* (1-24), rate slabs `{from_minutes*, to_minutes*, hourly_rate_source*, custom_hourly_rate or multiplier, display_order*}` |
| attendance-tracking-settings | name*, office_location*, start_date*, is_active, policies `{attendance_type, is_location_required, is_live_location_track, is_face_scanner, is_geofencing_required, is_block_poor_gps_status, geofence type, lat, lon, radius}`; `assign-employees`, `active-list` |
| schedules | name*, effective_start_date, end_date, office_location_id*; publish, duplicate, assign-shifts, assign-employees, conflicts, repeat (date*, recurrence type/interval/end, weeks_of_month, max 2 shifts) |

## Devices and integrations

- Device: attendance_location_id*, model_id, name*, short_name, brand_name, serial_number*, ip_port, is_active*, enable_push, deviceUserName and devicePassword (conditional on vendor), cloude_id, note.
- Device location: office_location_id*, attendance_device_vendor_id*, is_active*, optional database_type/host/port/name/username/password (pull from vendor database).
- Actions under `attendance-service/devices`: get-serial-number(-v2), check-connection, sync, push, clear-and-push, switch-status, switch-connection, user push/bulk-push/sync/push-status/remove-batch, hv-credential-update, gateway-vendor, gateway-models/:vendor, `PATCH location/:id/access-type`.
- Device user: device_employee_no*, device_employee_role, device_employee_password (4-8), device_employee_card_no. Copy between devices: `{source_device_id, targeted_device_id, employee_id}`. Log filter: device_ids, log_status, date range.

## Bank, payment and facilities

- `payment-channels` (bank or digital): name*, short_name, swift_code, stock_code, type, origin, address, is_active; `active-list?type`; system ones are linked to a landlord channel.
- `payment-channel-branches`: payment_channel_id*, name*, routing_number* (5-9), short_name, branch_code, swift_code, email, phone_code, phone_number, address, is_active.
- `employee-payment-channels`: bank, branch, routing number*, account number, digital banking provider, payable_number (pattern).
- `asset-types`: name* (2-60), is_active*. Asset request: asset_type_id*, note, required_by.

## Form builder

- `forms` CRUD, `forms/batch-remove`, status toggle.
- Payload: `{title, fields[]}`; field `{id, field_type, label, order, is_required, options[{id, value}], is_date_with_time (date), file_type, maximum_number_of_files, maximum_each_file_size (file)}`.

## Salary setup

- Components: GET `payroll-service/payroll-components` returns `{name, short_name, code, meta_key, group (Earning/Deduction), type (Addition/None), category (Structural/Adjustable/none), is_taxable, is_basic, is_gross, is_active}`. Edit and status only; no create.
- Seeded set: Gross, Basic, House Rent, Conveyance, Medical, Food and Travel Reimbursement, Mobile Bill, Special Allowance, Festival and Performance Bonus, Fuel Bill, Sales Commission, Overtime, Leave Encashment, Miscellaneous, Tax Deducted at Source; most have an "(Adj)" adjustable twin.
- Structures: `payroll-structures` CRUD, status, remove-batch; `config/` gives selectable components and structure types (Gross). Each line: payroll_component_id, figure_type (percentage or Formula), amount/percentage, depends_on, formula over component codes. Lines must total 100%.
- Do not copy: the client evaluates formulas with `new Function`. Ours uses a safe expression parser on the server.
- Assignment: `employee-salaries`: employee_id*, payroll_structure_id, amount*, tax_amount, component_values[{payroll_component_id, value}], effective_from, change_reason, accept_offer, operation_id; `:id/increment`, `:id/reschedule`, `calculate` (preview), `unassign`, `status`, `dating-state`, breakdowns.

## Payroll setup

- Pay schedule: name*, short_name, pay_period, effective_start_date, end_date, month_start_day/end_day, week_start_day, custom start/end dates, office_location_id*; status, remove-batch.
- Step 2, deduction policies per schedule: PUT `pay-schedule-policies/:id`, per type `{assignment_id, deduction_policy_type_id, is_enabled, is_default, selected_policy_id}`.
- Also in settings: working_day_calculation_type (for example actual_calendar_days), working_day, currency precision and adjustment.

## Deduction policies

Types (tenant switches Active/Inactive, `PATCH deduction-policies/types/:id/status`):
late arrival (count), early departure (count), combined late/early, late arrival (minute), early departure (minute), absent, missed checkout, sandwich absent, unpaid leave.

Endpoints: GET `deduction-policies/types`; GET `deduction-policies/:typeId/all`; GET/PUT `deduction-policies/:id`; POST `deduction-policies`; PATCH `:id/status`; POST `:id/set-default` (form `type`); DELETE with `{ids}`.

Payload:

```
{ name*, short_name, deduction_policy_type_id*, is_default, status: Active|Inactive,
  rules: [ {
    tier_no,                 // 0 for the default (repeating) rule
    rule_scope: tier_rule | tier_fallback | default,
    fallback_priority,       // fallbacks only
    count_type, count_value, // e.g. every 3 occurrences
    deduction_from: salary | leave_balance,
    leave_type_id,           // leave_balance
    payroll_component_id,    // salary, a specific component
    deduction_unit_type: basic | gross | flat_rate | basic_plus_flat_rate | gross_plus_flat_rate,
    deduction_value,         // days
    deduction_unit_value,    // flat amount
    has_repeat_policy, repeat_value: number | "continue"
  } ],
  // sandwich type only
  sandwich_mode: OFF | BOTH_SIDES | EITHER_SIDE | BEFORE_ONLY | AFTER_ONLY,
  sandwich_includes_weekend, sandwich_includes_holiday, sandwich_max_bridge_length }
```

Logic readable from the data: up to 5 tiers; each tier can fall back to another source when the first cannot apply (leave balance empty, then salary); a default rule repeats beyond the tiers. Example seeded policy: 3 late/early occurrences take 1 leave day, falling back to 1 day of gross.

## Payroll run

- `periodic-payrolls`: list, get, rename, `recalculate/:id` and `recalculate-payslip/:id` (`?refresh_deduction_config=true`), `recalc-status?ids`, `payslip-recalc-status`, `unassigned/:id`, breakdowns. Recalculation is asynchronous and polled.
- `payroll-adjustments`: create/approve for admin, self and line manager; payslip adjustment: employee_id*, payroll_component_id*, requested_periodic_payroll_id*, requested_amount*, adjustment_type* (one-time or recurring), effective dates.
- Payslip correction: payroll_employee_payslip_breakdown_id*, component, requested_amount*, note*.
- Exclusions `employee-payroll-exclusions`: preview `{employee_id, exclude_from, exclude_to}`; create adds reason, operation_id, remove_pending_payslips, remove_payslip_ids; extend, resume, cancel send `{..., version, reason, operation_id}`. Copy this: idempotency key plus optimistic version.
- Disbursement `disbursement-groups`: name*, payment_channel_id*, expected_at, payslip ids; move/remove employees, channel coverage check, disburse percentage or per payslip, disbursed `{disbursed_at, is_scheduled, is_confirmed*, has_advice_email, bank_paper_receiver_email}`, history.
- Leave encashment lines can be settled into a periodic payroll.

## Employee records beyond the basics

Profile sections: personal and identity numbers, address, family, education, employment history, training, achievements, disciplinary action, service book, separation (type*, last_working_day*, resignation and notice dates, files), assets, on-duty requests (categories with review SLA, purpose, site, geofence).

## Landlord: tenants, subscriptions, gateway

| Endpoint | Notes |
|---|---|
| GET `organizations` | company_name, short_name, contact, status, package, package_type, expiry_date, payment_due_day, is_google_maps_enabled, is_connected_gateway, gateway id/token, partner_id |
| `organization-request` | list, comments, on-review, approve, reject, resend email, status |
| `organizations/*` | approved, reject, status-update, create-database, processing-task, tenant-sync, gateway-sync, impersonate |
| GET `organizations/find-addon/:id`, PUT `organizations/addon-update/:id` | `{is_google_maps_enabled, package*, package_type*, addons[], remove_ids[], expiry_date, payment_due_day}` |
| `tenant-permissions` | parent_id, name*, slug*, code, backend_route*, method*, action*, is_active (landlord owns the tenant permission catalog) |
| `tenants-leave-types` | name*, title*, meta_key*, short_name*, applicable_gender_type*, description* (pushed to tenants) |
| `attendance-device-vendors` | name*, short_name*, brand*, description* |
| `partners`, `demo-signups`, `app-versions`, `contact-us`, `landlord-dashboard/*`, `landlord-report/*` | support areas |

- Packages in code: freemium (5 employees), mini (10), starter (25), lite (50), standard (100); monthly or other package type; add-ons: extra employees, extra devices, live location tracking; add-on expiry date.
- Neither app showed payment collection, invoices or a gateway checkout. Billing and payment gateways are our own design (`docs/plan/02-TENANCY-AND-BILLING.md`, `07-INTEGRATIONS.md`).

## What to take into our design

1. Versioned, immutable published policies with simulate and clone (leave); apply the same to deduction, overtime and payroll rules.
2. `operation_id` and `version` on every money or state change.
3. Server-side quotes and previews before submit (leave charge, salary calculate, exclusion preview).
4. Asynchronous recalculation with status polling or push.
5. One consistent list, bulk and status convention (theirs mixes POST/PUT/DELETE; ours should not).

## Reporting Studio (enabled on the tenant app)

Base `reporting-studio/`: GET reports, overview, activity, modules, access, catalog, catalog/:dataset, templates, lookup-options; POST templates/:key/reports, definitions/validate, reports, reports/:id/{publish, duplicate, archive, restore, reset-to-template, preview, run, exports}; GET/PUT reports/:id/draft; GET runs/:id/{pages, employees, groups}; PUT favourites; GET exports/:id, /download; POST exports/:id/cancel. Creates send `request_key`; changes send the expected revision.

Definition: `{title, mode, dataset{id,version}, select[{ref,kind,label}], rowFilter{kind,operator,terms[]}, parameters[], groups, grouping{levels, metrics[{ref,aggregation}]}, sort[{ref,direction}], statistics[], presentation{type,showSubtotals}}`.

31 datasets, 34 templates (employee, attendance, overtime, break, leave, rest, asset, live location). Payroll is listed as not connected.

## Assets

- `assets-v2` (`/:id`, details, events, photo, recovery, transition), `assets-v2/assignments/:id/waive-receipt`, `receipt-issues`, `requests`, `reports`; `employee/assets/{current, history, team}`, `assignments/:id/{acknowledge, issues}`; `employee/asset-requests` (returns, cancel, update-status, requestable-types, returnable-assets).
- Fields: type name*, is_active*; asset status*, employee_id, asset_id*, note; request asset_type_id*, required_by, assignment_id*, condition_note, preferred_return_date.
- The demo tenant has no assets or types, so list item shapes are unknown.
