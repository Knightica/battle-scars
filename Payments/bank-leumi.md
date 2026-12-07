# Bank Leumi business banking

**Use for:** A business ILS account: bulk transfers by Masav file, single typed transfers, reading past transfers. File format: `masav.md`
**Status:** Active

**TL;DR:** Bulk ILS transfers go in as a Masav file (the Hapoalim layout with a `5` totals line, see `masav.md`); choose the software type "חשבשבת, פיננסית, שקלולית" at upload. The account export carries no payee accounts, so payees come from each transfer's details on the website.

## Setup & access

- Leumi business online banking, the account holder's own login. No API.
- Payee bank details: from earlier transfers' details on the website, then kept in a payees table of your own.

## Scars & gotchas

- **The "דו"ח תנועות בחשבון" export has no payee accounts** - It is an HTML table saved as `.xls` (parse it as HTML, not as Excel) with only branch, account, date, description, reference, debit, credit, balance and notes. The payee's name and bank-branch-account appear only in each transfer's details on the website ("העברה אל: <name> <bank-branch-account>"), so take payees from a screenshot of those rows.

- **File upload asks for the software type** - Leumi decodes the 16-character name field per payroll software (each shifts Hebrew by a different offset). For a cp862 builder pick "חשבשבת, פיננסית, שקלולית"; a wrong pick garbles names, and 3+ invalid characters in one field fail the file.

- **A typed transfer ("העברה לחשבונות אחרים") ends with a signature PDF** - "ניהול חתימות": order number, amount, debit account, status בוצע. It is the payment confirmation to send the bookkeeper.

- **A Masav upload shows on the statement as two lines grouped by receiving bank, not one per payee** - One line carries the payees at Leumi (bank 10), the other the payees at other banks, and the per-transfer fee comes as two more lines, one per group. The short export cuts descriptions to truncated codes (a "העברת משכ" prefix plus a number for the other banks, the fee lines cut the same way), the website export spells them out ("העברת משכורת", "עמ.גל"י לבנקים"); a transfer typed in the form posts alone under a "העברה דיגי" description. Neither `.xls` names a payee, only the website's per-payee transfer list does, so record each upload's split by receiving bank when it is sent, or the bookkeeper cannot reconcile the lines.

## Conclusions / best practices

- Keep one payees table so the next file needs no screenshots; queue every payment and archive each upload by date.
- Compare Leumi's preview (row count, total) with your own decode of the file before approving.
