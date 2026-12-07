# Israel Electric Corporation (חברת החשמל, IEC)

**Use for:** Business electricity contracts and bills: moving a contract or its bills to another account holder, billing questions
**Status:** Active

**TL;DR:** IEC does not open requests by email: use the online request form on iec.co.il. Its text field takes 450 characters and attachments have a size cap (a 13 MB PDF was refused, 4.5 MB went through). Log the request number and chase after about a week.

## Setup & access

- Requests: the online request form (פנייה מקוונת) on iec.co.il. The contract number and the company's details are needed; for a company we attached its signatories document (פרוטוקול מורשי חתימה).
- An email to IEC gets an automatic reply saying a request cannot be opened by email.

## Scars & gotchas

- **No requests by email** - A request emailed to IEC was refused with an automatic reply ("לא ניתן לפתוח פנייה באמצעות כתובת דוא"ל"). Use the online form from the start.

- **450-character limit on the request text** - A longer text is cut off by the form. Put the detail in an attached letter.

- **Attachment size cap** - A 13 MB scanned signatories PDF was refused; shrunk to 4.5 MB (macOS Quartz `Reduce File Size`, see `Infra/macos.md`) it went through.

- **The quick-pay link in IEC's SMS can arrive with `%26` where `&` belongs, and the page then asks for an invoice number you do not have** - Replace `%26` with `&` in the address and the page opens the unpaid bill directly, with no login. Card payment shows a fee notice (8 NIS for every extra 1,000 above 10,000), but the receipt for a payment above that showed no surcharge, so check the card statement. The receipt goes to the email typed at payment.

- **Email bills for a company need IEC's own enrollment form, and the 'חשבונית במייל' topic is the wrong door** - The form 'הצטרפות לשירות חשבונית במייל' (3 pages: customer name and ח.פ, contact person, a signatory's signature with the company stamp, page 3 = all contracts or a list) goes in with a lawyer's or CPA's signatories confirmation. In the online request form the topic 'חשבונית במייל' leads to a personal login; submit as a corporation under 'צירוף מסמכים - כללי' instead. The answer is promised within 1 to 5 business days.

- **The online account of a company's contracts belongs to whoever registered first** - Bills and notices reach that user's private email and nobody else sees the contracts online. IEC's answer: it can delete the registered user so the right person registers again.

- **After the email-bill request, IEC may ask for a lawyer's declaration, and the service still needs an activation click** - IEC asked for a lawyer's or CPA's declaration or its power-of-attorney form, because the signatories letter listed several signatories with conditions. A reply quoting the clause that lets one signatory with the company stamp act alone up to a limit (an email-bill enrollment carries no money) was accepted the same evening. IEC then sent a separate email from noreplys@dpd.iec.co.il ('אישור הצטרפות לשירות קבלת חשבון החשמל במייל') whose link has to be clicked; the page confirms 'השירות הופעל בהצלחה'.

- **A contract managed by another online user cannot be added to a second login** - Adding a business contract to a second user failed with "managed by another user". The way out is IEC's digital-support form (move the management of the contracts to the new user) with an attorney letter, a board resolution and the incorporation certificate attached; answer within about a week. The form rejects uploads whose file name is over 100 characters (upload a short-named copy), and its street field autocompletes and appends text (clear it and pick the suggestion).

- **A waiver of IEC's power of attorney form holds for one request only** - IEC's digital support asks for its form 'ייפוי כוח לקבלת מידע וביצוע פעולות' with a lawyer's confirmation when the signatory letter lists several signatories with conditions. One request (email bills) went through on a reply citing the letter's sole-signatory clause, letter attached; the next request (moving the online account management), about a week later, got the same form demand from another agent. Expect it on every request and answer it each time; whether the clause reply also works for account management is untested.

## Conclusions / best practices

- Before opening a request: contract number, the signatories PDF under 5 MB, the ask in under 450 characters.
- Save the request number and open a follow-up task for the answer date (about a week after filing).
