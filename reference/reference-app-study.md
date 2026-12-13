# Reference app study (2026-12-13)

Two apps studied read-only. We borrow features and flows, not their code, branding or data.
- Tenant app: `thevortexbytz.rn-fe-stage.hq.kuiperz.dev` (staging).
- Landlord app: `pilot.rysenova.com`.

Not seen: live location tracking (add-on off), leave earning (ledger off), payroll run screen (no data), mobile app.

## Landlord console
| Area | What it does |
|---|---|
| Dashboard | Requests by state, new tenants, add-ons sold, employee totals (active, inactive, suspended, archived); today, week, month |
| Demos | Trial organisations with start, expiry and extension count |
| Organisation requests | Sign-ups with package, billing cycle, partner, verification time, pending or review state, manual add |
| Organisation list | Search; filter by package, partner, status; subscription expiry and grace days; payment status; detail panel with comments |
| Organisation actions | Impersonate, deactivate, sync, change subscription, run processing tasks, view database details |
| Subscription editor | Monthly or yearly, package, add-ons (employees, attendance devices, live location), feature list |
| Partners | Company, contact, partner code, request and organisation counts, status |
| Tenant master data | Leave types; permission registry (about 800 entries: module, action, HTTP method, route, order, code); device vendors (brand, models, database type) |
| Contact | Messages from the public site |
| App | Mobile app versions: version code, platform, release date |
| Reports | Employee statistics per organisation |
| ACL | Landlord users and roles |

## Tenant app: daily screens
| Area | What it does |
|---|---|
| My Space | Today's attendance, leave balance, pending requests, shift week view, holidays, birthdays, manager and reports |
| Workspace | Team-level dashboard |
| Employees | List, peers, teams, groups |
| Employee profile | General, personal, employment, schedules, bank, family, education, training, employment history, disciplinary, achievements, addresses, documents; completion percentage; office location history |
| Attendance | Daily log (shift, in, out, break, worked, overtime, difference, violation), live tracking, period summary |
| Leave | Employee balance, my balance, my statement, account statement, carry statement, by session |
| Schedules | Shift list with assigned employees, weekly duty roster |
| Requests | Attendance, leave, payslip, encashment, employee separation |
| Payroll | Employee salaries (gross, earning, deduction, net, status), payslips with summary, my salary and history |
| Payroll Hub | Payroll runs, payslips, exclusions; amounts can be masked |
| Assets | All, mine, history, peers |
| Calendar | Leave, schedules and holidays; mine or workspace |
| Reports | All and individual summary, asset, attendance (all, late or early, individual, overtime, break, activity log, daily log, summary, live tracking, device log, rest day balance, rest due), leave (status, balance, exceptions), payroll (salary sheet, summary, individual, disbursement); star favourites |
| Languages | English, Bangla, Arabic (right to left), French |

## Tenant app: settings
| Area | What it does |
|---|---|
| Profile | Password, notification preferences, login sessions and devices, display preferences |
| System | Company details and logo, system info, employee creation rules (email or phone required, manual or automatic number, login method), employment changes saved directly or by approval |
| Notifications | Per event and recipient: mobile push, web push, email, SMS, WhatsApp, priority |
| Login devices | Who is signed in on which device |
| Subscription | Package, cycle, expiry, features, add-on usage |
| Form builder | Custom forms and company documents |
| HR | Teams, groups, shifts, office locations, sessions (year) |
| Attendance | Deduction policies; tracking method per office (mobile, web, device); overtime before or after shift; breaks |
| Employment | Types, divisions, departments, grades, designations, degrees |
| Approvals | Pipeline per request type and session (line manager, supervisor, department head, groups); leave route rules with a test tool; rest correction requests; delegation |
| Leave | Legal leave types; per type and employment type: days a year, maximum paid and unpaid, consecutive days, minimum service; versioned policies; earning; rest staffing rules |
| ACL | Users and roles |
| Salary | Structures (gross-based) and components in five groups |
| Payroll setup | Pay schedules (type, effective dates, office) with deduction policy |
| Bank | Banks, branches, digital banking |
| Facilities | Holidays, holiday groups, asset types |
| Integrations | Attendance devices and locations |

## Payroll details
- Component groups: earning (add), deduction (subtract), arrear (add), incentive (add), reimbursement (add).
- Component types: structural (part of the structure) and adjustable (entered per period).
- Default components: basic, gross, house rent, conveyance, medical, food, mobile, fuel, travel, special, social media, overtime, performance bonus, festival bonus, leave encashment, sales commission, miscellaneous.
- Deduction policy types: early departure by minute or count, late arrival by minute or count, combined late and early, absent, sandwich absent, unpaid leave, missed check-out.

## Where we should do better
- Salary structure also basic-based and formula-based, not only gross-based.
- One approval engine for every request type, not per-screen variants.
- A guided payroll run with a clear state at each step.
- A report builder, not only fixed reports.
- Settings that load without "too many requests" errors: cache reference data.
- Never show database details in the landlord UI.
