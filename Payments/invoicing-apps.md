# Israeli invoicing apps (getting the PDF)

**Use for:** Fetching the real document (PDF) behind the "you got an invoice / receipt" emails that Israeli invoicing apps send, when collecting supplier or freelancer documents
**Status:** Active

## Setup & access

None of the links below needs a login. Save every link in the message, turn each into the PDF as shown here, and check the result with `file` before using it.

## Scars & gotchas

- **morning (Green Invoice)** - `mrng.to/...` short links redirect to the PDF (`curl -L`). A `pages.greeninvoice.co.il/documents/view?d=<token>` link is a viewer; the PDF is at `https://www.greeninvoice.co.il/api/v1/documents/download?d=<token>` (more in `greeninvoice.md`).

- **ezcount** - The emailed link opens a viewer page; add `&nc=1` to the same link to get the PDF.

- **payme** - The document is served at `invoicing-prod.payme.io/files/<id>`.

- **YPAY** - The email's link is an `awstrack` click-tracking URL. The real address is URL-encoded after `L0/`; decoded, it is `ypay.co.il/api/v1/download?...`, which returns the PDF.

- **yeshinvoice (`yeshbe.co`) and PayPlus invoices (`inv.payplus.co.il/view`) are JavaScript pages** - curl gets an empty shell. Render them with headless Chrome (`--headless --dump-dom <url>`) and take the page's own download link; yeshinvoice's is `api.yeshinvoice.co.il/api/user/DownloadInvoice?key=<key>`.

- **Sumit** - Documents also come from senders of the form `c+<id>@sumit.co.il`. A search over known invoicing senders that leaves out sumit.co.il misses them (a receipt was missed that way).

- **invoice-maven and iCount mails carry a direct PDF link** - invoice-maven (common with osek patur freelancers): the mail's `app.invoice-maven.co.il/s/d?c=1&d_id=...&f=document_<uuid>.pdf` link returns the PDF with plain `curl -L`, no login (the same document also goes out as a WhatsApp link `app.invoice-maven.co.il/d/o_...`). It cancels a wrong receipt with a minus receipt marked "ביטול קבלה", then a new one (the sequence: receipt with VAT, minus receipt, right receipt). iCount: the "לצפייה" link `app.icount.co.il/hash/p_print.php?code=...` (drop the utm params) returns the PDF; the mail itself attaches only a logo.
