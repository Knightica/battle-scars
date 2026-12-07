# Claude API (Anthropic)

**Use for:** Email intent classification, contact extraction from CC fields, AI-drafted personalized emails, JSON extraction from unstructured text.
**Status:** Active

## Setup & access

- API key via `ANTHROPIC_API_KEY` (keep it in a local secret store, e.g. macOS Keychain, not in source or a dashboard UI).
- Model IDs and pricing change; consult Anthropic's official docs (docs.anthropic.com) for current model names and rates rather than hardcoding them.

## Scars & gotchas

- **Claude wraps JSON in code fences** - responses sometimes arrive as ` ```json\n{...}\n``` ` instead of bare JSON. `JSON.parse()` on the raw string will throw. Strip the fences before parsing (a simple regex on the response string is sufficient). Treat the response as potentially fence-wrapped even when you instruct Claude not to.

- **Hebrew name transliteration, fallback + retry bump** - a char-by-char Latin fallback unblocks immediately when the API call fails; bump the Anthropic SDK `maxRetries` from the default 2 to 5; re-run later (e.g. nightly) with the proper API call. Useful for lead-intake and signup tasks.

- **Use a low-cost model (e.g. Claude Haiku) for Hebrew-to-English name transliteration before writing to a downstream system** - when a system requires English names (e.g. a CRM), transliterate Hebrew names at low cost before every write.

- **Invoice and receipt extraction from a PDF `document` block is fast and accurate, but free-text fields come back with en dashes** - A 24 KB SaaS invoice read in about 4 s with vendor, date, currency, total, VAT and a correct category pick from a supplied list. The description arrived as `Sep 11<en dash>Oct 11`. If your house style bans en and em dashes, tell the model to use plain hyphens and also replace U+2013 and U+2014 in code, since the prompt alone is not a guarantee.

- **Israeli DD/MM dates get read as US MM/DD** - A date written `05/03/<year>` (5 March) comes back as `<year>-05-03` (3 May), which can land outside the period the system expects and fail the save. State in the prompt that Israeli documents use DD/MM/YYYY, and add a code guard: if the date is in the future or over 60 days old and the day/month swap is a recent past date, use the swap.

- **Scraped web text can hold lone UTF-16 surrogates, and the API refuses the whole request** with a 400 "invalid high surrogate" (seen on a Message Batches submit). Clean every scraped string with `String.prototype.toWellFormed()` (Node 20+) before it goes into a prompt.

- **An API key's expiry is fixed when it is created: it cannot be extended, and an expired key cannot be re-enabled** - The Console offers 3 hours, 1 day, 7 days, 30 days, a custom duration or Never, and the Admin API's Update API Key only changes `name` and `status`. An expired key answers `401 authentication_error`, and a job that catches its AI errors breaks silently (a manual-entry fallback hides the failure). For anything unattended: a service-account key (Anthropic's recommendation for shared workloads; workspace keys are legacy) with Expiration Never. Anthropic emails the key's creator 7 days before expiry, but only for keys with a lifetime of 14 days or more.

- **A key that is not scoped to a workspace must send `anthropic-workspace-id` on every request,** or the API answers 400 `invalid_request_error` ("This API key is not scoped to a workspace..."). A caller that sends only `x-api-key` fails, so pick the workspace when creating an automation key.

## Conclusions / best practices

- Use Claude to classify email intent and extract introduced contacts from the CC field: more robust than regex against varied sender styles.
- Prefer AI-drafted emails over fixed templates for responses that depend on context (e.g., cancellation emails that reference the specific cancellation reason). Results are more personalized and require fewer template variants.
- Always strip ` ```json ` fences before parsing.
- This file covers integration scars only. For model selection and pricing, see Anthropic's official docs.
