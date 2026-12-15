# T032: subscriptions, invoices, proration, grace, suspension, dunning

Central database. `Core\Billing\Billing` is the only thing that moves a company between billing states. Payment itself
(T033, T034) calls `recordPayment`; screens (T035, T037) call `subscribe`, `changePlan` and `cancel`.

## Model
- `plan_prices` per plan, cycle (monthly, yearly) and currency. Money is `numeric(12,2)`, whole minor units in code.
  No prices are seeded: the landlord sets them (T036).
- `subscriptions`: one per company. `price` is what the current period was charged in full, so a change can credit
  the unused part. `pending_plan_id` is a downgrade waiting for the period end.
- `invoices` and `invoice_lines`: append-only. Once issued only `status` may move, and only out of `open`. The lines
  add up to the total, checked by the database when the transaction ends. One subscription invoice per period (unique index).
- `dunning_notices`: one row per invoice and reminder step, so a reminder is never sent twice.

## Rules
- **Subscribe:** the plan applies at once; the first invoice is due in 7 days. The company stays `trial` until paid.
- **Upgrade (dearer plan):** applies now. Invoice = new price for the time left minus the old price for the time left,
  each rounded to the cent, halves up. **Downgrade or equal price:** applies when the period ends, at the new price.
  A change waits while any invoice is open, and is refused once the next period is invoiced (paid or not): that invoice was priced for the plan then chosen.
- **Renewal:** the next period's invoice is issued 7 days ahead, due at the period end. The next period starts when it
  is paid and the old one is over; paid late, it still starts at the old end.
- **Unpaid:** from the due date (or the end of an unpaid trial) the company moves `past_due` (full access), after 3
  days `grace` (full access), after the plan's grace days `suspended` (read-only: any non-GET is refused with
  403 `suspended`), after 30 days `cancelled` and the subscription ends. Each step is logged in `tenant_state_changes`.
  A state only moves forward on its own; after a long gap every step is still taken and logged, in order.
- **Paid:** back to `active`, unless another invoice is still overdue.
- **Cancel:** the subscription ends at the period end; the next invoice is voided. A voided invoice cannot be paid.
- **Dunning:** the owners get a reminder 0, 3, 7 and 14 days after the due date; after a gap only the latest step.
- **Replays:** `recordPayment` on a paid invoice does nothing, so T033's webhooks can be replayed.

## Run
`billing:run` hourly (scheduler): renewals, state changes, reminders. Time is `now()`, UTC.

## Not done
Tax and refunds, a payment for a cancelled company (needs a refund), a different billing cycle on change, add-on
invoicing, partner commission. A month period starting on the 31st drifts to the 28th.
