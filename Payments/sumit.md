# Sumit (סאמיט)

**Use for:** Bookkeeping software used by Israeli accounting firms. Supplier invoices go in by email to the company's expense box (`<company number>@expense.co.il`) or by WhatsApp from an authorized phone; the bookkeeper books them from there
**Status:** Active

## Setup & access

- Expense box per company: `<company number>@expense.co.il`. Authorized senders (mails and phones) are managed in the company's Sumit settings ("מיילים מורשים לשליחת הוצאות"); every user of the business is authorized by default.
- WhatsApp uploads work from one registered contact phone per company.
- Auto-reply: the expense box answers each batch with "קיבלנו! ... יחד עם N קבצים מצורפים" from `support@sumit.co.il`. An ack check can count those replies against what was sent.

## Scars & gotchas

- **The "יצוא נתונים" XLSX from the expense-files screen is an index, not a ledger** - Columns: upload date, download URL, employee, notes, status, return reason, upload method, source phone or mail. No supplier, no amounts. Amounts only exist after the bookkeeper books the document. To get numbers out, download the files and read them with a vision model, or ask the office for the booked expense ledger.

- **Download links are public** - `https://app.sumit.co.il/crm/downloadfile/<uuid>/` returns the file (jpeg or pdf) with no session; a whole batch can be pulled with curl. Treat the export file itself as sensitive.

- **Status values seen** - `נקלט בהצלחה`, `נמחק`, `קובץ כפול (נמחק)`, `הוחזר מהנהלת חשבונות` (the return reason column carries the bookkeeper's text, e.g. "זו לא חשבונית מס"), `נקלט (תויק לדוח השנתי)`. A delivery note or a till receipt without VAT breakdown gets returned; only tax invoices are booked.

- **No auto-reply for an alias sender (open)** - A batch sent from a send-as alias address landed in the company's expense module but no "received N files" reply came back, while batches from the parent mailbox get one within a minute. Until explained, an ack check should only warn on a missing reply.

- **Allocation numbers** - Invoices above the threshold without a מספר הקצאה cannot be booked or VAT-reclaimed; the office removes them and asks for a re-issue.
