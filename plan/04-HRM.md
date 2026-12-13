# HR, attendance, leave, shifts, approvals

## Organisation and employees
- [ ] Companies, office locations, divisions, departments, grades, designations, employment types, degrees
- [ ] Teams, groups, supervisors, line managers, org chart
- [ ] Employee list, peers, directory; bulk import
- [ ] Profile: general, personal, employment, schedules, bank, family, education, training, history, disciplinary, achievements, addresses, documents
- [ ] Employee number manual or automatic; login by email, phone or number
- [ ] Changes to employment data: direct or through approval; full history with effective dates
- [ ] Onboarding checklist; separation (resignation, termination) with clearance and final settlement
- [ ] Service book, training, on-duty requests (categories with review time limit, site and geofence)
- [ ] Settings and fields per area: `docs/reference/api-and-settings-reference.md`

## Attendance
Owned by the `coderstuff-attendance` NestJS project, with devices, live location, shifts and roster.

- [ ] Sources: device, mobile (geofence, selfie), web (IP rule), manual with approval, import
- [ ] Tracking method per office or employee group
- [ ] Raw punches kept unchanged; daily result recalculated from punches and rules
- [ ] Daily log: shift, in, out, breaks, worked, overtime, difference, violations
- [ ] Policies: grace, late, early, half day, absent, sandwich, missed check-out, break
- [ ] Overtime before or after shift, with approval and caps
- [ ] Correction requests; period lock once payroll uses it
- [ ] Live location (add-on) with consent and retention limit
- [ ] Summary and individual views

## Daily attendance job
- [ ] Runs every day at 00:01 UTC, one child job per tenant
- [ ] Creates a row per employee for today and tomorrow in the office timezone, so every timezone has its row before the shift starts
- [ ] Row: shift with start and end as UTC instants, day type (working, weekend, holiday, leave, rest, no shift), status scheduled
- [ ] Unique on employee, date and shift; running it again changes nothing; any date can be rerun
- [ ] Later changes (leave approved, roster, holiday, joiner, separation) update the row by event, unless the period is locked
- [ ] A night shift belongs to the date it starts
- [ ] A second job every 15 minutes closes days whose check-out window has passed: absent, late, early, overtime, missed check-out
- [ ] A late punch (offline device) recalculates its row
- [ ] Alert when a tenant has no rows or the job did not finish

## Shifts and roster
- [ ] Shift templates (including night and split), rotations, weekly duty roster, publish
- [ ] Rest day rules and minimum staffing
- [ ] Holidays and holiday groups per location

## Leave
- [ ] Leave types with legal defaults per country
- [ ] Policy per type and employment type: days, paid and unpaid caps, consecutive days, minimum service, gender, half day, attachment rule
- [ ] Versioned policies assigned by group
- [ ] Ledger: grant, accrual, use, carry forward, expiry, encashment (every change is a ledger entry)
- [ ] Balance, statement, account and carry statements by leave year
- [ ] Calendar of leave, shifts, holidays

## Approval engine (shared by all modules)
- [ ] Request types: leave, attendance correction, overtime, payslip, encashment, separation, profile change, expense, loan, asset, later purchase and journal
- [ ] Steps: line manager, supervisor, department head, role, group, named person; any or all; sequential or parallel
- [ ] Route rules by condition (type, days, amount, department, grade), with "test a request"
- [ ] Delegation, escalation after time limit, comments, attachments, send back
- [ ] Pipelines versioned; a running request keeps the version it started with
- [ ] One inbox on web and mobile

## Other HR (release R2)
- [ ] Recruitment and applicant tracking
- [ ] Performance goals, review cycles, appraisal
- [ ] Training and learning
- [ ] Benefits, loans and salary advances (loans ship with payroll)
- [ ] Engagement surveys, HR analytics

## Self service and assets
- [ ] My space: today, balances, requests, schedule, holidays, team
- [ ] Manager workspace
- [ ] Asset types: requestable, registration number required, owner required
- [ ] Assets: register with code, photo, value and location; available, allocated, on repair, damaged, archived
- [ ] Assignment with receipt acknowledgement: pending, acknowledged, disputed, waived; issues with reason and resolution
- [ ] Requests to get or return, through the approval engine: pending, in review, approved awaiting assignment, assigned, awaiting return, received, rejected, cancelled
- [ ] Recovery of damaged or unreturned assets; asset history; my, team and peer assets
- [ ] Separation clearance lists unreturned assets
