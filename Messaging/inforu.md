# InforUMobile (SMS)

**Use for:** Transactional SMS: member OTP codes and event signup received / approved / rejected notices. An alternative to WhatsApp for guest communication.
**Status:** Active

## Setup & access

- Account console: `cloud.inforu.co.il`. The username, the API token and the base64 `username:token` credential (with the `Basic ` prefix) live in a secrets store.
- Token: account settings (gear) > API Tokens > create, type **Basic Authentication**, IP restriction **allow all IPs** (Netlify functions and Trigger.dev have no fixed egress IP). Unlimited validity.
- Auth header on every call: `Authorization: Basic base64(username:token)`.
- Docs are a Postman collection, not a page: `https://apidoc.inforu.co.il/` embeds `documenter.gw.postman.com/api/collections/15332030/TzeWFTF1`; fetch that JSON to read request bodies.

## Scars & gotchas

- **Send SMS** - `POST https://capi.inforu.co.il/api/v2/SMS/SendSms`, body `{"Data":{"Message":"...","Recipients":[{"Phone":"05XXXXXXXX"}],"Settings":{"Sender":"<SENDER>"}}}`. Phone in local `05X` form (convert from 972-canonical). Success is `StatusId: 1` with `Data.Errors` empty; anything else is a failure to alert on.

- **Sender IDs with a space are allowed** - a two-word sender passed the whitelist and delivered, despite the docs saying no spaces. Check with `POST /api/v2/SMS/Whitelist/SenderIdIsAllowed`, body `{"Data":{"SenderId":"<SENDER>","CustomerId":<id>,"Username":"<user>"}}` (all three fields, or you get `Missing SenderId`).

- **Credential ping** - `POST /api/v2/Admin/GetQuota` with `{"Data":{}}` returns `StatusDescription: Success` on a valid token; use it after every rotation.

- **OTP body format for phone autofill** - first line `Your code is 123456. It expires in 10 minutes.`, blank line, LAST line `@<your-domain> #123456` (origin-bound, iOS and Android autofill, Android Chrome WebOTP with `navigator.credentials.get({otp:{transport:['sms']}})` on the page). Keep bodies plain ASCII with straight quotes and no emoji so they stay GSM-7 (160 chars per segment instead of 70).

- **Delivery is fast but not instant** - carrier side, up to a minute at times; the page should say so and offer email as a visible second channel rather than a hidden fallback.

- **A second sender name works on the same account with no extra registration** - login codes arrive with the sender name you pass.

## Conclusions / best practices

- One sender module with channels (SMS first when the token exists, email second, WhatsApp only as the legacy path) so a funnel can switch providers by env.
- Never paste the token or the base64 credential into chat; keep them in a secrets store and rotate in the dashboard if they ever leak.
