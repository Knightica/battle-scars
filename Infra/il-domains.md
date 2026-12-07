# .il domains (ISOC-IL registry)

**Use for:** Israeli domains (`.co.il`, `.org.il`): registrar transfers, whois checks, renewals.
**Status:** Active

## Setup & access

- Registry: ISOC-IL. Read a domain's record with `whois -h whois.isoc.org.il <domain>`. Plain `whois <domain>` works too, but prints IANA's long `.IL` block first, so a `head` on it shows only registry boilerplate.
- A transfer needs the EPP (auth) code from whoever holds the current registrar account. On an inherited site that can be a previous developer, not the client.

## Scars & gotchas

- **The transfer email goes to the registrant, not to whoever requested the transfer** - ISOC-IL mails the address in the registrant record (can be an old personal mailbox), so the request sat on an "awaiting approval" status at the new registrar until we found the mail. Before requesting, read the registrant email in whois and warn its owner.

- **That email only offers an objection link, and silence approves** - The registrant saw only an "object" option. With no objection the transfer completed on day 5 (whois `changed: ... (Transferred)` five days after the request). Plan cutovers around that window.

- **Nameservers and validity do not move with the domain** - After the transfer whois still listed the old host's nameservers (the site kept resolving to the old server), `validity` stayed at its old date and `status` read `Transfer Locked`. DNS and renewal are separate steps at the new registrar.

## Conclusions / best practices

- Read whois from `whois.isoc.org.il`, check the registrant email, request the transfer, expect it about 5 days later, then switch nameservers and renew at the new registrar.
