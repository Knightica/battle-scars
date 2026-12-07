# Isracard business portal (ישראכרט לעסקים)

**Use for:** Card acquiring (Isracard, plus Premium Express for Amex) and its merchant portal biz.isracard.co.il: batches, payouts, fee invoices
**Status:** Active

## Setup & access

- Login with the owner's ID plus the business (supplier) number. Users can be added per person, for example for the bookkeeper.
- Every Excel export downloads as `table.xlsx`, `table (1).xlsx` and so on: tell them apart by the title row inside.
- מידע כספי > הפקדות: the batches (ריכוזים) the terminal sent, per day: gross, net, voucher count.
- מידע כספי > זיכויים עתידיים: scheduled payouts per date (gross, fee, VAT, net) plus a "יתרה עד היום" line.
- מידע כספי > זיכויים קודמים and שוברים: past payouts, and each transaction with its payout date.
- דוחות כספיים > חשבונית מס: the monthly fee invoice PDF per issuer (Isracard and Premium Express each issue their own). It lists every payout of the month by credit date: gross, discount, fee, VAT, net.

## Scars & gotchas

- **Never compare Isracard's month (by payout date) with the register's month (by sale date)** - Payouts lag about a week: a weekly payout on Sunday for the previous Sunday to Saturday, small daily payouts, and extra payouts on fixed days of the month. A first pass that compared them by week showed a false gap. Compare the register with הפקדות, and the payouts with the bank.

- **הפקדות equals the register's card total, day by day** - Against the POS Z report's `אשראי` column (see `beecomm.md`): a day goes out in the next morning's batch, Friday and Saturday on Sunday, and on busy nights the terminal may send part on the same day. Read the running difference, not single days.

- **Fee invoice PDFs through `pdftotext -layout` come out reversed and split** - The Hebrew comes out reversed and numbers split (`1,234 .56`). Fee-only lines (gross 0, negative net) come off the next payout.

- **Hapoalim statement rows for Isracard payouts come in two forms** - `ישראכרט` (routed, `תנועה מנותבת בגין ניוד`) and `ישראכרט בע"מ(` (direct) are both Isracard payouts with the merchant id (`מזהה <merchant number>`); `אמריקן אקספרס` credits are Amex payouts and its debits the company card bill.

- **Isracard emails only a notice, never the invoice PDF** - The mail says an invoice is waiting in the portal.

- **Online credits files (קבלת מידע Online) open only with the merchant's own files code** - With more than one merchant on Isracard, a file that will not open with one merchant's code may belong to another: try the other codes before calling it broken.
