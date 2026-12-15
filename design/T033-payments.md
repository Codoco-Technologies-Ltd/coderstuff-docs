# T033: payment gateways (SSLCommerz, bKash), webhook replay is safe

Central database. `Core\Billing\Payments\Payments` turns a gateway's word into a paid invoice by calling
`Billing::recordPayment`. A gateway class only starts a payment and checks one (`Gateway` interface); Nagad and bank
transfer (T034) are two more classes and a name in `config/billing.php`.

## Flow
1. The company owner calls `POST /v1/billing/invoices/{invoice}/pay` with `{gateway}`. It is outside the read-only
   group, so a suspended company can pay. A `payments` row opens (`initiated`, our id is the gateway's reference) and the
   reply is `{url}`: where to send the payer.
2. The payer comes back to `GET|POST /payments/{gateway}/return` (browser). Their company's billing screen follows with
   `?payment=applied|unapplied|failed|pending`.
3. SSLCommerz also calls `POST /webhooks/payments/sslcommerz` (IPN). bKash has no webhook: its return is the only signal.
   Anything but 200 makes a gateway call again.

## What is believed
Nothing in a callback. It only names the payment (`tran_id` for SSLCommerz, `paymentID` for bKash). The gateway is then
asked: SSLCommerz validation API with the `val_id`; bKash `execute`, and if that does not say Completed (a replay),
`payment/status`. The answer must match the payment: our reference, the amount to the cent, the currency. SSLCommerz
`risk_level` 1 (held for review) is not paid yet; the IPN that follows its release pays it.

## Replays and races
- `applied` and `unapplied` are final: a callback for them is answered from our record, the gateway is not asked.
- Otherwise the payment row is locked, the invoice is paid and the payment marked in one transaction. Two callbacks at once:
  the second waits, then finds it done. `Billing::recordPayment` is idempotent on its own.
- A gateway that cannot be reached decides nothing: 503 to the IPN, `pending` to the payer, and the next call decides.
- `failed` is not final: a held payment released later still pays.
- `unapplied`: money came, but the invoice was already paid (another payment) or void. It is kept for a refund (T034 lists them).
- The database refuses one gateway receipt on two payments, and an `applied` payment without a receipt.

## Setup
Keys are env vars (`.env.example`): `SSLCOMMERZ_STORE_ID`, `SSLCOMMERZ_STORE_PASSWORD`, `BKASH_APP_KEY`, `BKASH_APP_SECRET`,
`BKASH_USERNAME`, `BKASH_PASSWORD`; base addresses default to the sandboxes. A gateway with no keys answers 422 `no_gateway`.
The callback addresses use `APP_URL`, so it must be the public API address.

## Not done
- bKash and SSLCommerz sandbox addresses and fields were written from public integration guides, not run against the real
  sandboxes (no keys here). Check them with sandbox keys before T037 relies on them.
- Refunds, Nagad, bank transfer, reconciliation report (T034). Which gateways are on is not in an API yet (T037).
- Billing details: SSLCommerz is sent a fixed address and phone until a company has its own.
- A bKash token is kept for 50 minutes; one revoked earlier fails the payment until it expires.
