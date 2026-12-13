# Salary and payroll

The most important part of R1. Money is decimal plus currency, never float.

## Service
Salary and payroll are their own NestJS project, `coderstuff-payroll`, owning the `payroll` schema.

| Needs | From | How |
|---|---|---|
| Employees, joining, separation, bank | core | events keep a local copy; API to confirm at run time |
| Unpaid leave, holidays | core | period API, snapshotted |
| Worked, late, early, absent, overtime | attendance | period summary API, snapshotted; period locked |
| Approval | core approval engine | request, then result event |
| Ledger journal | core Finance | `payroll.run.approved` event, idempotent |

## Setup
- [ ] Components: groups earning, deduction, arrear, incentive, reimbursement; structural or adjustable; taxable flag; ledger account
- [ ] Calculation: fixed, percent of basic or gross, formula (safe expression language, no code execution), table lookup, manual
- [ ] Structures: gross-based (default) and basic-based, per office location and grade
- [ ] Salary assignment per employee with effective date, history, revision and increment, bulk assignment
- [ ] Pay schedules: monthly, semi-monthly, weekly; effective dates; location; cut-off day; pay day; deduction policy
- [ ] Deduction policies: late (minute or count), early (minute or count), combined, absent, sandwich absent, unpaid leave, missed check-out
  - Up to 5 tiers plus a repeating default rule; each tier can fall back to another source (leave balance, then salary)
  - Deduct from leave balance or salary: basic, gross, a component, flat amount, or basic/gross plus flat
  - Sandwich modes: off, both sides, either side, before only, after only; include weekend and holiday; maximum bridge length
  - One default per type, assigned per pay schedule; versioned and immutable once published, with simulate
- [ ] Money and state changes carry an idempotency key and a record version
- [ ] Exclusions: preview, create, extend, resume, cancel, with reason
- [ ] Banks, branches, digital banking, employee payment channel and split

## Run lifecycle
```
draft → calculating → review → in approval → approved (locked) → disbursing → paid → closed
```
- [ ] Choose schedule and period; exclusions listed with reason
- [ ] Pre-run checks: missing salary, bank, attendance not locked, pending requests
- [ ] Calculate in queued batches; rerun one employee without repeating others
- [ ] Review: compare with last period, variance flags, manual adjustments with reason
- [ ] Approval pipeline; preparer cannot approve
- [ ] Lock: inputs and results are snapshotted and never edited
- [ ] Payslips: web, mobile, PDF, email; password option
- [ ] Disbursement sheet per channel (bank transfer file, mobile wallet), mark paid, failed items
- [ ] Journal to the finance ledger
- [ ] Corrections and arrears go into a later run, never edit a closed one
- [ ] Off-cycle runs: bonus, festival bonus, final settlement

## Extras
- [ ] Overtime, leave encashment, sales commission
- [ ] Loans and advances with installments
- [ ] Payslip and encashment requests
- [ ] Mask amounts on screen; view permission per field

## Bangladesh pack (rules confirmed by an accountant before release)
- [ ] Income tax slabs, rebate and minimum tax, versioned by assessment year; tax deducted at source
- [ ] Provident fund (employee and employer), gratuity, workers' participation fund
- [ ] Festival bonus, maternity benefit, overtime as required by labour law
- [ ] Statutory statements and tax certificates

No rate is hard-coded; every rule has an effective date.

## Engine rules
- Pure and deterministic: same snapshot gives the same result.
- Every line of a payslip can explain how it was computed.
- One result per employee per period per run (database constraint).
- Golden-case tests for proration, mid-month joiners and leavers, revisions, rounding and tax. No release without them.

## Reports
Salary sheet, payroll summary, individual payroll, disbursement sheet, tax deduction, provident fund, variance, cost by department.
