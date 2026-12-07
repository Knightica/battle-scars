# Masav (מס"ב) bank transfer files

**Use for:** Paying many beneficiaries in one Bank Hapoalim or Bank Leumi upload (salaries, pension funds, suppliers, freelancers, refunds by transfer)
**Status:** Active

**TL;DR:** A fixed-width 128-character credit file: one `K` header, one `1` line per transfer, one totals line (`S` at Hapoalim, `5` at Leumi), CRLF line ends, transaction type `006`. Hebrew names must be cp862, reversed (visual order) and right-aligned in 16 characters (English capitals also pass). A business with no institution code of its own can put any 8 + 5 digits there. Both banks accepted every file built this way.

## Setup & access

- Upload in Bank Hapoalim business online banking (מס"ב upload). The bank shows the parsed rows before approval: check names, amounts and the total there.
- Bank details per payee: bank (2 digits), branch (3), account (up to 9); keep them in your own payees table.

## Scars & gotchas

- **Field layout that the bank accepts (verified byte for byte against an uploaded file)** - `K`: `K` + institution(8) + `00` + payment date YYMMDD + `0` + `001` + `0` + creation date YYMMDD + sender(5) + `000000` + sender name right-aligned in 30, spaces to col 125, `KOT`. `1`: `1` + institution(8) + `00` + `000000` + bank(2) + branch(3) + `0000` + account(9) + `0` + ID `000000000` + name(16) + amount in agorot(13) + reference(20) + period YYMMYYMM(8) + `000` + `006` + 18 zeros, padded to 128. `S`: `S` + institution(8) + `00` + payment date + `0` + `001` + total agorot(15) + 15 zeros + count(7) + 7 zeros, padded to 128.

- **Hebrew names: cp862 (DOS Hebrew), reversed, right-aligned** - Windows-1255 is rejected, and 7-bit old-code fails on א (the backtick it maps to is a forbidden character).

- **Keep one always-open queue, not ad-hoc files** - Payments approved between runs get lost in chat and email threads; a queue file that is rebuilt into the upload on every change, plus a dated archive folder per upload, keeps an audit trail. Only add a payee once their invoice or receipt has arrived.

- **Masav pays shekels to Israeli accounts only** - A foreign IBAN or a EUR/USD amount cannot go in the file; pay it as an FX transfer in the Hapoalim portal, see `bank-hapoalim.md`.

- **Bank Leumi takes the same layout, but the totals line starts with `5`** - Leumi's own spec ("מבנה קובץ מסב - הערות פיתוח לאומי") calls the totals record `5` where Hapoalim takes `S`; header and movement lines are byte-identical. At upload Leumi asks for the software type, which sets how names are decoded: pick "חשבשבת, פיננסית, שקלולית" (cp862). For bank 10 accounts Leumi reads only positions 28-35 (8 digits). Names in English capitals and digits pass unchanged. A first upload built this way was accepted and paid; more Leumi notes in `bank-leumi.md`.

- **A pension fund's deposit account is per fund, not per employer** - A fund's employer notice gives every employer the same account, so one company's notice serves another company's employee; the employer and employee are matched by the payroll report through the payroll software, not by the account. Pay first, then send the bookkeeper the bank confirmation so they report it.

## Conclusions / best practices

- Generate the file from a queue, never by hand; decode it back with your own tool and compare with the bank's preview before approving.
- Pay only rows whose document matched (amount, VAT status, addressed to the company).
