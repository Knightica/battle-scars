# Rivhit

**Use for:** Israeli invoice generation (חשבונית מס קבלה and credit notes); automated post-payment receipts triggered by PayPlus IPN
**Status:** Active

## Setup & access

- Document creation: `POST /Document.New` with bearer auth.
- Document listing (for idempotency pre-check): `GET /Document.List` filtered by date range; scan `comments` field for the transaction UID.
- Env var `RIVHIT_DOCUMENT_TYPE_INVOICE_RECEIPT` - see document-type gotcha below before trusting this value.

## Scars & gotchas

- **Allocation number (מספר הקצאה) is driven by the customer `id_number` on `Document.New`** - Israel's חשבונית ישראל reform requires a Tax Authority allocation number on tax invoices above a phased amount threshold (pre-VAT: ~₪25k in 2024, ₪20k 2025, dropping toward ₪5k by 2028). Rivhit requests and stamps the allocation number **automatically** for qualifying invoices - the ONE thing the integration must supply is the customer's ת.ז. in the `id_number` field of the `Document.New` body (typed int in the docs; send the 9-char string to preserve leading zeros). No dedicated allocation-number field exists in the request/response schema. If the ID isn't passed, no allocation number can be requested and the invoice is non-compliant above the threshold. Prerequisite: the Rivhit account must be enabled for the SHAAM allocation-number integration (account-level setting, not an API flag). Field confirmed against the live Document.New API reference.

- **Allocation threshold is inclusive at 5,000** - An invoice of exactly 5,000 before VAT with the buyer's ח.פ came back with an allocation number. Treat 5,000 as needing one and always pass `id_number`. A buyer's ח.פ can be looked up in the Companies Registrar dataset on data.gov.il: `datastore_search`, resource `f004176c-b85f-4542-8901-7b3176f9a054`, `q=<company name>`.

- **Allocation number 0 on a qualifying invoice usually means the Rivhit to Tax Authority connection lapsed** - `id_number` set, above the threshold, while earlier documents got a number. There is no API to request it: renew the connection in Rivhit, then request the number from the UI.

- **`Document.New` validates the customer's `id_number` check digit** - A mistyped ח.פ returns HTTP 500 `error_code -28 INVALID_ID_NUMBER` and nothing is issued. Verify the number in the companies registry, never drop it to get past the error.

- **Manual B2B invoice without a customer record** - `Document.New` with `customer_id: 0` and the name in `last_name` (no `create_customer`) issues the document without creating a Rivhit customer. Use `find_by_mail` + `create_customer` + `id_number` only when the buyer needs an allocation number.

- **Double-invoice incident: multiple duplicate invoices from one real charge** - Root cause: PayPlus fired the IPN twice (dual-callback config bug, see payplus.md) and `Document.New` was not idempotency-guarded. Several duplicate Rivhit invoices were created from a single real charge. Fix: tri-state blob read (hit|miss|error) keyed on transaction UID as the fast layer, plus a `Document.List` pre-check by tx UID covering the last 2 days (scan `comments` field). Both layers must pass; fail-closed when both return unknown (miss on both = do not issue).

- **Env var `RIVHIT_DOCUMENT_TYPE_INVOICE_RECEIPT=3` is MISLEADING** - In one environment this variable was set to `3`, but the actual paid-invoice document type is `2` (חשבונית מס קבלה). Type `3` in Rivhit is חשבונית מס זיכוי (credit note). Trusting the env var name without verifying against the Rivhit account docs will cause paid invoices to be issued as credit notes. Verify the real document type per account before wiring anything up.

- **Refunds: issue a type-3 credit note with negative amounts - never delete** - Israeli tax law prohibits deleting or editing issued documents. To offset a billing error, issue a new document of type 3 (חשבונית מס זיכוי) with negative amounts matching the original. This produces a valid paper trail without altering the original.

- **Receipts are a separate module: `Receipt.New` / `Receipt.TypeList`, not in `Document.TypeList`** - `Document.TypeList` lists 16 types and none is a standalone קבלה, which looks like "no negative receipt possible". `Receipt.TypeList` shows receipt_type 1 = קבלה. A bank-transfer refund is recorded with `Receipt.New` `{receipt_type: 1, customer_id, payments: [{payment_type: 9, amount_nis: <negative amount>, ...}]}` (bank fields as in the next scar); full refund chain = type-2 invoice receipt + type-3 credit note + negative receipt, customer balance back to 0.

- **Standalone receipt against an earlier חשבונית מס: `Receipt.New` payment-row field names** - `Receipt.New` with `receipt_type: 1`, `customer_id`, `send_mail: false` and `payments: [{payment_type: 9, amount_nis, due_date, bank_code, branch_number, bank_account_number, description}]` records a bank-transfer receipt. The field names come from the API's own help page (`RivhitOnlineAPI.svc/help/operations/ReceiptCreate`) and were verified live: `due_date` is dd/MM/yyyy and prints as תאריך פרעון (set it to the real transfer date or the PDF shows the issue date). The names `branch_code` and `bank_account` are silently ignored, so the PDF prints branch and account as 0 and keeps only the bank name. Request-level `closed_document_type` + `closed_document_number` link the receipt to the invoice and close it. `check_only: true` validates without issuing; `prevent_duplicates: true` exists; `Receipt.Cancel` exists. `Receipt.TypeList` returns types 1 to 4 with null names.

- **`is_closed` on a tax invoice says nothing about payment** - A standalone receipt without `closed_document_*` never closes the invoice, so paid invoices stay `is_closed: false`. Before calling an invoice unpaid or unreceipted, check `Receipt.List` (receipts often carry `customer_id: 0`, match by name and amount) and `Customer.Balance` (0 means the books balance).

- **`Document.List` does not return standalone receipts (קבלה)** - A payment recorded against an earlier חשבונית מס (type 1) is a separate receipt that only `Receipt.List` (same token + from_date/to_date) returns; filter `receipt_type_name == "קבלה"` and `is_cancelled == false` (the rest are "קבלה מחשבונית מס" mirrors of type-2 docs). A collected-money report built on `Document.List` type 2 alone undercounts and shows paid invoices as open.

- **`Document.List` ignores `document_type`; `Document.Details` has no PDF link** - Passing 1, 2, 3 or 6 returns the same full list for the date range, every type mixed, so filter on each row's `document_type` yourself. Receipts are not in it: use `Receipt.List`. `Document.Details` returns items and payments but no PDF link: for an old document's PDF, take it from the email it was sent in (the API only hands out `document_link` at issue time).

- **`Document.List` with `include_link: true` is unreliable for PDF links** - On a list of well over a hundred documents, `document_link` came back for exactly 1; the rest were null. `Document.Details` has no link either: take the PDF from the email it was sent in, or give the bookkeeper the document numbers (they have Rivhit access).

- **Rivhit `users` API returns 405 for all write operations (Arbox integration context)** - When integrating Rivhit with Arbox user data, any PATCH / PUT / POST to the Rivhit `users` endpoint returns HTTP 405. The endpoint is read-only; user mutations must go through the Arbox side or the Rivhit dashboard directly.

- **PayPlus double-callback is the primary trigger for duplicate invoices** - Any system that calls `Document.New` from a PayPlus IPN must treat idempotency as non-optional. The single-callback-source rule (dashboard URL or per-request `refURL_callback`, never both) is the upstream prevention; the blob + Document.List guard is the downstream catch. See payplus.md for the full analysis.

## Conclusions / best practices

- Always idempotency-guard `Document.New` with at minimum a blob/cache layer keyed on transaction UID. Add a `Document.List` pre-check as a second layer; fail-closed when both are unknown.
- Verify the real document type for the specific Rivhit account - do not trust env var names alone.
- Offsets and refunds use type-3 credit notes with negative amounts. Never attempt to delete or edit issued documents.
- The primary integration risk is PayPlus callback misconfiguration, not Rivhit itself. Follow the single-callback-source rule in payplus.md.
- For Arbox integrations: user mutations go through Arbox or the Rivhit dashboard; the Rivhit users API is read-only (405 on writes).
