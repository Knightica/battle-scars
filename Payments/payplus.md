# PayPlus

**Use for:** Hosted-page payment links (standing orders, one-off charges) for Israeli merchants; IPN webhook for server-side payment confirmation
**Status:** Active

**TL;DR:** Auth header is `JSON.stringify({api_key, secret_key})`, not Bearer. The IPN webhook body is **sparse and unsigned - never trust it**: always phone home to `/PaymentPages/ipn` with the UID to get real status, approve only on that verified answer (tied to your own record, 503 otherwise), and store *that* UID, not the dashboard row ID. Use **exactly one** callback channel (dashboard OR per-request `refURL_callback`), never both, or you double-issue invoices. Ship a manual "mark paid" button from day one.

## Setup & access

- API key + secret live on the merchant account. Set as `PAYPLUS_API_KEY` + `PAYPLUS_SECRET_KEY` in env.
- Also need `PAYPLUS_PAYMENT_PAGE_UID` (the specific hosted-page UID from the PayPlus dashboard).
- Base URL (production): `https://restapi.payplus.co.il/api/v1.0`
- Base URL (sandbox/dev): `https://restapidev.payplus.co.il/api/v1.0` - sandbox hosted pages resolve to `paymentsdev.payplus.co.il`. Sandbox keys 403 against the production base (see scar).
- Do NOT use the `payplus-il` npm SDK - it is stale and has no TypeScript types. Use direct `fetch` + JSON.
- Generate a link: `POST /PaymentPages/generateLink`
- Verify a transaction: `POST /PaymentPages/ipn`

## Scars & gotchas

- **API permission is account-level, not code-level** - "THIS COMPANY DONT HAVE THE PERMISSION TO USE THE API" means the merchant account has not had API access enabled by PayPlus. Contact PayPlus support to flip the flag. The code is fine; no redeploy needed once support enables it.

- **Authorization header is JSON-stringified, not Bearer** - The `Authorization` header must be `JSON.stringify({ api_key: apiKey, secret_key: secretKey })`. This is not a standard Bearer token. Getting this wrong gives an auth error with no other hint.

- **IPN body is sparse and unsigned - never trust it alone** - The server-to-server IPN POST body does not contain authoritative status or the canonical subscription UID. Always phone home to `POST /PaymentPages/ipn` with the UID from the body to get the real status and the canonical UID. Real-world ghost-payment incident: a customer paid but their row stayed pending because the handler trusted the sparse body instead of verifying. PayPlus does not sign IPN callbacks at all (verified against the official PayPlus PHP SDK source; no signature header exists to validate), so phone-home verify is the only defense.

- **Standing order with no charge at signup = no IPN at signup** - PayPlus fires the IPN on *charges*. A recurring standing-order page configured with no immediate charge (first charge scheduled for a later date) approves the order with zero transactions, so the webhook never hears about the signup: the row stays in the hidden "awaiting payment" state while PayPlus shows the order approved. Fix is pull, not push: store the `page_request_uid` from `generateLink`, then verify it via `POST /PaymentPages/ipn { payment_request_uid }` on the customer's return to `refURL_success` and on every load of the admin queue; `status_code "000"` + `data.uid` is the canonical standing-order UID. Keep the webhook for the charges that follow.

- **Response shape varies between data and transaction keys** - The `/PaymentPages/ipn` response may put `status_code` and `uid` under `data` OR under `transaction` depending on the payment type. Check both: `root.data ?? root.transaction`. `status_code === "000"` means success.

- **Canonical subscription UID comes from the IPN verify call, not the dashboard** - The dashboard shows a row ID (e.g., `<dashboard-row-id>`) which is NOT the API UID. The IPN verify response (`data.uid` or `transaction.uid`) gives the canonical standing-order UID. Backfilling the wrong ID will break subscription lookups.

- **Per-request refURL_callback + dashboard callback = double-fire** - Having BOTH a dashboard callback URL AND `refURL_callback` in the per-request body causes every charge to fire the callback twice, which downstream double-issues invoices. The fix is exactly one callback source. Rule: either (a) set the callback URL in the PayPlus dashboard only and omit `refURL_callback` from the request body, or (b) pass `refURL_callback` per-request only and leave the dashboard callback empty. Never both. Customer-redirect URLs (`refURL_success`, `refURL_failure`, `refURL_cancel`) are safe to pass per-request in all cases.

- **Dashboard "return method: get" controls customer redirect only, not IPN** - The PayPlus dashboard setting "שיטת החזרת מידע: get" governs how the browser redirects the customer after payment. It has nothing to do with the server-to-server IPN, which is always POST. Shipping a GET webhook handler because of that setting is wrong.

- **Middleware can silently 404 your webhook path** - On a split-subdomain app, Next.js middleware was rewriting `/api/payplus/webhook` to a prefixed path, returning 404. PayPlus retries silently failed. Fix: add `/api/*` to the middleware passthrough list. Check your host-split or rewrite rules whenever a webhook stops firing.

- **Hosted Fields may not be enabled** - If `generateLink` returns `hosted_fields_uuid: null`, Hosted Fields are not active on that payment page. Use the hosted-page URL in an iframe instead. Iframe config: 640px height, `allow="payment"`. The postMessage round-trip works because PayPlus redirects back to your domain on completion (same-origin, so `window.top` receives it). After several embed iterations the final working pattern is: iframe of the hosted page with per-session `refURL_callback`, `target="_top"` for the customer redirect, and the dashboard redirect method set to GET to avoid POST/303 browser method-preservation issues.

- **Always add a manual mark-paid escape hatch** - Webhook delivery can fail even with correct config. Add an admin action (server action + button) to mark payment as set up manually. This lets non-engineers resolve stragglers without engineering involvement.

- **IPN fail-closed posture** - If the phone-home verify call to `/PaymentPages/ipn` fails (network error or unparseable response), return 503 and let PayPlus retry. Do NOT fall back to trusting the unsigned IPN body (`statusCode === "000"` from body alone). The same goes when the verify call answers but does not confirm the payment: a handler that then approves on the body's own status lets a forged notice produce a real invoice. Approve only on PayPlus's own verified answer, tied to your own record, and answer 503 otherwise. Retry + idempotency dedupes repeat calls safely.

- **Phone number must be `972XXXXXXXXX` (digits only, no `+`)** - PayPlus rejects phone numbers with a leading `+` or other formatting. Pass raw digits only: `972` prefix followed by the 9-digit local number with no separators or plus sign.

- **Dual-layer duplicate-invoice guard** - A robust guard before issuing any downstream invoice from an IPN uses two layers: (1) a blob/cache keyed on transaction UID as the fast layer, fail-closed; (2) an invoice-provider pre-check by tx UID (e.g. list recent documents over the last 2 days, scan the comments field) before issuing. Both layers must pass; fail-closed when both return unknown (miss on both = do not issue).

- **Company billing: route the invoice to the company tax ID, not the individual payer** - When the PayPlus form includes a company name and a 9-digit Israeli company ID (ח.פ), the downstream invoice must target the company `id_number` field rather than the individual payer. Issuing to the wrong entity is a tax compliance problem.

- **One payment page can back multiple funnels - but charge method is page-level** - `amount` is sent per-request, so a single PayPlus payment-page UID can serve several funnels at different prices (e.g. a base price plus multiple seasonal prices all sharing one page). BUT the charge method (one-time vs recurring standing order) is fixed on the page itself, not per-request, so funnels that must differ on charge method (e.g. recurring subscription vs one-time purchase) need separate payment pages, not one shared page.

- **Gate record-creation behind the verified IPN, not form submit** - Writing customer/contract rows (and sending confirmation emails) at form-submit time means abandon-at-payment leaves orphan rows in the approvals queue and emails a non-paying lead. Create rows in a hidden "awaiting payment" state on submit, then flip them to visible + send emails only from the IPN webhook (make it idempotent by keying off the hidden status), with the manual mark-paid button as the escape hatch if the webhook never fires.

- **Sandbox keys need the `restapidev` base - the production base 403s them misleadingly** - Sandbox/dev API keys must call `https://restapidev.payplus.co.il/api/v1.0`. Hitting the production base `restapi.payplus.co.il` with sandbox keys returns `403 {"message":"API_KEY / SECRET_KEY ARE INCORRECT"}` - reads like bad credentials but actually means wrong environment. Sandbox hosted pages live on `paymentsdev.payplus.co.il`. Corollary: to reprice a static hosted-page link, just re-`generateLink` on the same `payment_page_uid` with a new per-request `amount` (verified - the hosted page then displays the passed amount); no dashboard edit needed, and the new link inherits the page's charge method (which stays page-level, so it won't convert a one-time page into a standing order).

- **Refunds via API: `POST /Transactions/RefundByTransactionUID`** - takes `transaction_uid` (the canonical UID from the IPN verify) + `amount` (partial refunds allowed, up to the original charge). The JSON-stringified `Authorization` header works on this endpoint too (the docs show separate `api-key`/`secret-key` headers; both are accepted). Success = `results.status: "success"`, and the response carries the refund's own new transaction UID + number. `initial_invoice` only works with PayPlus Invoice+ - accounts on an external invoicing provider must issue the credit note (Israeli חשבונית מס זיכוי) themselves. Verified end to end on real refunds.

- **Foreign-card refunds can be blocked by the acquirer** - A foreign Visa cleared by Isracard (`clearing_name: isracard`, `issuer_name: foreign-card`) refused both `Transactions/Cancel` (transaction-not-found after deposit) and `RefundByTransactionUID`, and the dashboard refund too: `300: אין הרשאה לסוג עסקה - הרשאת סולק` (no acquirer permission for this transaction type). It is a terminal permission, not a bug; refund by bank transfer or ask PayPlus/Isracard to enable it. Check `issuer_name` via `PaymentPages/ipn` with the transaction_uid before promising a card refund.

- **403 error 1010 = IP allowlist, on ALL endpoints, even from a previously working machine** - PayPlus rejects requests from non-allowlisted IPs with `403 {error code: 1010}` regardless of endpoint (`/Transactions/*` AND `/PaymentPages/ipn` both). Credentials are irrelevant; the same request succeeds from allowlisted egress. Workaround when the dashboard allowlist can't be touched: run the call from infrastructure that is already proven to reach PayPlus in prod (e.g. deploy a temporary secret-protected serverless function on the site whose IPN phone-home already works, invoke it, then delete + redeploy). An office IP got 1010 on both endpoints while the site's own egress worked first try.

- **`TransactionReports/TransactionsHistory` returned zero rows for one terminal, under every date-key variant and even with no dates** - The dashboard showed the transactions. `Transactions/View` needs a transaction uid or more_info. Treat the API as unreliable for such a terminal and read the dashboard (screenshot) for amounts and approval numbers.

- **Payment links (`payments.payplus.co.il/l/<uid>`) have no API lookup** - `PaymentPages/ipn` answers `can-not-find-payment_request_uid`, `PaymentLinks/*` endpoints do not exist, and the page's own `api/payment-pages/payment-request/<uid>` is 405 outside the browser. The payer's name, amount and approval number come from the dashboard only.

- **Hosted page shows its own "חלק אחרון: מילוי פרטים אישיים ואמצעי תשלום" block** - It appears even when the customer object is sent. `generateLink` takes `add_user_information:false` (and `hide_identification_id:true`) to drop it. Sent once, not yet verified against a live payment; if the block persists, the switch is on the payment page in the dashboard.

- **`TransactionReports/TransactionsHistory` ignores the date range and returns only today's transactions** - `fromDate`/`untilDate` and `from_date`/`to_date` were both tried (count=1). Confirm older charges another way (bank, invoicing system, dashboard). `PaymentPages/generateLink` sets installments with `payments` (max) + `payments_selected` (preselected); no separate min/max fields.

- **Installments per payment: read them per transaction** - Verified live on every payment checked. `POST /api/v1.0/PaymentPages/ipn` with `{transaction_uid}` returns `credit_terms` (`regular` / `payments`), `number_of_payments`, `first_payment_amount`, `rest_payments_amount`. The uid sits in each IPN-issued Rivhit document's `comments` ("PayPlus tx: <uid>"), readable from Rivhit `Document.List`, which is easier than `TransactionReports/TransactionsHistory` (returned 0 rows for one terminal). Cleared by Isracard or Amex per card (`clearing_name`).

- **Decline code 4 ("שגיאה: סירוב. העסקה לא אושרה, קוד שגיאה: 4") is the card issuer refusing, not the integration** - Seen on a 1 NIS test charge from a cardholder abroad; the same flow then succeeded. Try another card or have the cardholder approve it in the issuer's app.

- **The merchant dashboard is `https://myaccount.payplus.co.il/`** - It is the "התחברות" link on payplus.co.il. `restapp.payplus.co.il` is not it.

- **Apple Pay and Google Pay on a PayPlus page need the acquirer to set the supplier number to 'ערך 3 טלפוני ואינטרנטי' at Shva** - Cal opened new supplier numbers as 'ערך 2', which does not support the wallets. PayPlus flagged it (notice relayed from Shva) but cannot change it: the request goes to the acquirer's account manager and should list every supplier number the business uses (מזדמנות and הו״ק).

- **The Shopify PayPlus app sends foreign buyers to a card page in Hebrew** - An English checkout with a US address, from a browser set to en-US only, redirected to a PayPlus page with `lang="he"`, right to left, every label in Hebrew (card holder name, month, year, pay). English exists only in a small menu under "עברית" at the bottom of the page. Shopify shows the method as "Credit card or alternative payments" and says the buyer will be redirected to it. On one store, foreign card payments fell to almost none while foreign PayPal orders went on. For a store that sells abroad, set the payment page's default language to English and check the page as a foreign buyer before launch. Tested from an Israeli IP; whether PayPlus picks the language by IP is not confirmed.

- **The verify answer cuts `more_info` to 100 characters; `more_info_2` comes back whole** - `PaymentPages/ipn` by transaction_uid returned `data.more_info` as a 100-character, unparsable piece of a longer JSON, while `more_info_2` held the full registration UUID (seen on real payments). Anything the IPN must read back (an order token, a registration id) goes in its own short field, never inside a long `more_info` JSON.

## Conclusions / best practices

- Auth header: always `JSON.stringify({ api_key, secret_key })`.
- After every IPN POST: call `/PaymentPages/ipn` to get the real status and canonical UID before updating your DB.
- Approve only on PayPlus's own verified answer, tied to your own record; answer 503 when the verify call fails or does not confirm.
- Choose one callback delivery channel (dashboard or per-request `refURL_callback`), not both.
- Store the UID returned by the IPN verify call, not the dashboard row ID.
- Ensure your web framework or middleware does not rewrite or intercept `/api/*` paths before the webhook handler.
- Build a manual mark-paid admin button from day one.
