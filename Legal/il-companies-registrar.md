# Israeli Companies Registrar (רשם החברות) on data.gov.il

**Use for:** Checking a counterparty's company number (ח.פ.) and name before it goes into a contract, quote or invoice, and against the stamp on a signed copy
**Status:** Active

**TL;DR:** Public, no key: `datastore_search` on the Companies Registrar dataset, by number or by name. A ח.פ. that passes the check digit can still belong to someone else: look the number up and compare it with the company's stamp.

## Setup & access

- `GET https://data.gov.il/api/3/action/datastore_search?resource_id=f004176c-b85f-4542-8901-7b3176f9a054&q=<ח.פ. or name>`, no auth. Records sit in `result.records`, with Hebrew keys: `מספר חברה`, `שם חברה`, `סטטוס חברה`, `תאריך התאגדות`, `שם עיר`, `שם רחוב`, `מספר בית`, `שנה אחרונה של דוח שנתי (שהוגש)`.
- The name field writes the gershayim as `~`: `בע~מ` for בע"מ. Match names with that in mind.

## Scars & gotchas

- **A counterparty's own contract template can print a wrong ח.פ. that still passes the check digit** - A draft can name the right company with the number of an unrelated company, carry it through every version and into the signed copy, while the number on the company's own stamp is the right one. Both numbers pass the ID check digit, so a checksum (or an invoicing tool's own validation) cannot catch it. Look up the number, not only the name.

## Conclusions / best practices

- Before a ח.פ. goes into a contract, quote or invoice: look it up by number, and the registry's name must match the party's name.
- When a stamped copy comes back, read the number on the stamp (`pdfimages`, see `Infra/poppler.md`) and compare.
