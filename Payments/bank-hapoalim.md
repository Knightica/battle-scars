# Bank Hapoalim business banking (FX transfers)

**Use for:** Paying a foreign supplier (EUR, USD to a foreign IBAN) from a Hapoalim business account. ILS batch payments: `masav.md`
**Status:** Active

**TL;DR:** Masav cannot pay abroad, and the FX batch upload needs a file format Hapoalim does not publish, so a foreign supplier is paid as a single FX transfer (העברת מט"ח) in the portal. Type the beneficiary in plain Latin letters, let the IBAN fill in the bank and check it against the invoice, pick the nature of transfer by what the money buys, and put only the invoice number in the remittance lines.

## Setup & access

- Bank Hapoalim business online banking, the account holder's own login. No API: every transfer is entered by hand.
- From the invoice: beneficiary name and address, IBAN, SWIFT, currency, amount, invoice number, Incoterm.

## Scars & gotchas

- **Masav (מס"ב) pays shekels to Israeli accounts only** - A EUR payment to a foreign IBAN cannot go in a Masav file at all; it is an FX transfer.

- **The FX batch upload (העברות במקבץ מט"ח וסח"ח, up to 500 rows) needs a file format Hapoalim does not publish** - No public spec turned up. For one or a few payments, enter single FX transfers; get the file spec from the bank's business desk before building a batch generator.

- **Beneficiary name and address in plain Latin letters** - SWIFT does not take diacritics (type é as e). The form splits the address into שם המוטב, רחוב, מספר בית, עיר, מיקוד, מדינה and מחוז (מחוז can stay empty).

- **The IBAN fills in the bank name, SWIFT and bank code** - Before entering it, validate the checksum (mod-97) and check that its bank code belongs to the SWIFT on the invoice; after, confirm the three filled-in values match the invoice.

- **Amount: choose סכום ופירוט חשבוניות and enter the invoice number with its amount** - The supplier can then match the payment to the invoice. Charges OUR (the sender pays all bank fees) so a prepayment arrives in full.

- **Nature of transfer (מהות ההעברה) follows what the money buys** - Goods bought abroad and shipped straight to a third country, never entering Israel: יבוא טובין > במעבר (טרנזיט). The advance-payment-for-import options describe goods coming into Israel. When the Incoterm puts freight inside the seller's price (CIP, CIF, CPT), the whole amount is goods, with no separate services line.

- **Remittance info (פרטי תשלום) is 4 lines of 35 characters (SWIFT field 70)** - Put only the invoice number (`PROFORMA INVOICE <no>` on line 1, the rest empty). Product words can trigger compliance screening at intermediary banks and hold the payment.

- **Other fields** - סימוכין בעו"ש is the reference on the account's own statement (the invoice number; leave it empty if the field rejects it). הערה לחותמים is an internal note for the approving signers. מוטב סופי (ultimate beneficiary) stays empty when the account holder is the supplier.

- **The business 'excelNewTransactions' export stops at about 510 rows** - Its header prints the requested range while the rows only cover the most recent stretch (515 rows with the header lines), with no warning. Read the first and last dates in the file, and export shorter ranges to cover a long period.

- **A payer's 'סיכום הוראה לביצוע העברה' is not proof of payment** - The business site's transfer summary says execution still depends on other signatories or the bank, and an order approved after 14:00 (12:00 on Friday) runs the next business day. Count the money only once it shows in the account. Also read the credit account printed on it: a payer holding an old bank letter can send orders to an old account that is still open.

- **The הו"ק confirmation PDF (בקשה להקמת הוראה לחיוב חשבון) names whoever set it up** - Under פרטי הלקוח המבצע it prints that user's name and ID number, next to the account, the institution code and name, the customer number at the institution, the cap and the expiry. A vendor that asks for the reference gets all of it, so check whose login made the authorization before forwarding the PDF. The bank returns any charge above the cap or after the expiry, and cancels an authorization unused for 24 months.

## Conclusions / best practices

- One FX transfer per invoice, with the invoice number in both the invoice breakdown and the remittance line, so both sides reconcile by number.
- Send the invoice and the bank's transfer confirmation to the bookkeeper the same day. A proforma paid in advance still needs the supplier's final tax invoice later.
