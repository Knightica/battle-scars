# Comax (POS / ERP, Israel)

**Use for:** Israeli retail POS + inventory. Pulling in-store sales, customers, items and stock out of the store's Comax into our own systems.
**Status:** Active (read-only phase)

## Setup & access

- Public SOAP 1.2 web services at `https://ws.comax.co.il/Comax_WebServices/<Service>.asmx`. Each `.asmx` page lists its methods and sample envelopes; append `?WSDL` for the schema. There are no published docs beyond these pages.
- Every method takes `LoginID` + `LoginPassword` in the body. The store gets these from Comax support (per store, possibly paid). Keep them in a secrets store.
- Services that respond with methods: `Sales_Service` (GetSales, GetSales_Receipts_Plus, GetSaleTran, Get_CustomerSales), `Receipts_Service` (Get_ReceiptDetails, Get_ReceiptPDF, Write_Receipt*), `Transactions_Service` (Get_CustomerTransactions_Json), `Customers_Service` (Get/Set_CustomerDetails*), `Items_Service` (balances, prices, CSV exports). `Documents_Service`, `Orders_Service`, `Inventory_Service` answer 200 with no methods.
- `Receipts_Service.Get_ReceiptDetails(FromDate, ToDate, CustomerID)` returns one typed row per receipt line (`DocNumber`, `DateDoc`, `StoreID`, `CustomerNm/Email/Pel/Tel`, `ItemID`, `ItemNm`, `Cmt`, `Price`, `PriceWithVat`, `PayType`, `ErrorMessage`). Group by `DocNumber` to get receipts. Best feed for "POS sales out".
- `GetSales*` return a `string` (report file, CSV or zip by `FileDataType`), not typed rows.

## Scars & gotchas

- **Every off-the-shelf Comax connector goes the other way** - Matat Comax ERP (Shopify app, $100 to $150/mo) and Bee1 sync catalog and stock out of Comax and push web orders in. None pulls POS sales out, so turning a POS sale into a web-shop order is a custom SOAP pull.

- **Date format for `FromDate` / `ToDate` is undocumented** - The Israeli dd/MM/yyyy is the working assumption until a real call confirms (unverified).

- **The service list page at the root prints only an internal IP** - Enumerate services by guessing `<Name>_Service.asmx`.

- **BinaPOS customer export (xlsx): title row first, headers on row 2** - Headers are `קוד`, `שם`, `קבוצה`, `כתובת`, `טלפון`, `נייד`, `דוא"ל`, `תאריך לידה` (dd/mm/yyyy). Group is free text, often empty. Address holds a country for foreign customers and a city for local ones. No purchase data.

- **BinaPOS invoices export (xlsx): one row per invoice, no line items** - Columns include `קוד לקוח` and `סה"כ` (ILS incl. VAT). Customer code 1 is `לקוח כללי` (anonymous walk-in); in the export we saw, the website had a code of its own. Expect most invoices on the walk-in code.

- **The same person often has two customer cards** - Hebrew and English spelling, or a typo. Dedupe by email, then phone, before importing anywhere.

## Conclusions / best practices

- Treat the SOAP response as untrusted: parse with `fast-xml-parser`, check `ErrorMessage` rows, and throw on them. Comax returns 200 with an error row rather than an HTTP error.
- Make the pull idempotent on `DocNumber` (tag or external id on the target side) and run a two-day window so a missed night self-heals.
