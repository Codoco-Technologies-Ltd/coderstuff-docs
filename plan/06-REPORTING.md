# Reporting and analytics

Goal: like Google Analytics. We ship sample reports and templates; users build their own without SQL.

## Parts
- **Semantic layer**: each module publishes datasets with named dimensions, measures, joins and permissions. Users pick from these only.
- **Explorer**: choose dataset, dimensions, measures; date range with compare to previous period or year; filters and segments; sort, top N; drill down; pivot.
- **Views**: table, pivot, line, bar, area, pie, KPI card, funnel, map later.
- **Saved reports**: private, shared to roles or people, starred.
- **Templates**: our ready reports; a user copies one and edits it.
- **Dashboards**: drag and resize widgets, one date filter for all.
- **Delivery**: schedule by email; export CSV, Excel, PDF; large exports run in the background.
- **Data API**: scoped report keys that a user can create, extend, regenerate and revoke.

## Report Studio behaviour (from the reference app)
- [ ] Library: default, custom, drafts, archived, favourites, recent activity; filter by module
- [ ] Draft and published revisions; publish checks the expected revision; duplicate, archive, restore, reset to template, template update notice
- [ ] Builder: columns, nested filters, grouping, totals, statistic cards, parameters a viewer may change
- [ ] Views: table, statistics, per individual; preview before publish
- [ ] Runs are paged by cursor; exports are background jobs that can be cancelled
- [ ] Fields marked sensitive; access scope shown to the user
- [ ] Starting limits: 40 columns, filter depth 4 and 50 conditions, 3 group levels, 5 sort keys, 100 values in a list
- [ ] HR datasets: employee (snapshot, joiners and leavers, documents, history, training and other profile sections), attendance (day, punches, breaks, corrections, planned and actual, overtime, activity), leave, rest, live location pings, asset custody
- [ ] Payroll datasets too; the reference app has not connected payroll yet

## Sample reports in the first release
Employee summary, headcount and turnover, individual summary, daily attendance, late and early, overtime, break time, device log, leave balance, leave status, salary sheet, payroll summary, payroll variance, disbursement sheet, asset report, activity log.

## Rules
- Row, field and tenant restrictions are applied by the server to every query and export.
- No raw SQL from users. Query time and row limits; heavy reports queued.
- Runs on a read replica. A column store (ClickHouse) only if measured volume needs it.
- Fixed statutory reports (payslip, salary sheet, tax) are versioned templates, so their layout does not drift.
- Later: natural-language questions that produce an explorer query the user can see and edit.
