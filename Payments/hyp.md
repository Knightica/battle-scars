# Hyp (Hyp Pay, formerly Yaad Sarig)

**Use for:** Israeli card clearing for WooCommerce and payment links: a hosted payment page (redirect or iframe) with Apple Pay, Google Pay and bit, card tokens, and documents through Hyp Invoice (formerly EZcount).
**Status:** Research (planned, in testing, no live traffic yet)

**TL;DR:** Point the terminal's success address at the plugin's `/?wc-api=WC_Gateway_Yaadpay` and leave declines on Hyp's page. Hyp's own WooCommerce plugin still carries the Yaad Sarig name, works only on the classic checkout, and shows the payment page as a redirect or an iframe. Nothing opens before the merchant signs Hyp's service agreement, the test terminal included. Invoicing is on by default and issues a document for every charge, so check what else issues documents before going live.

## Setup & access

- Contact: the merchant's Hyp account manager (WhatsApp).
- Docs: https://developers.hyp.co.il/pay (GitBook). Append `.md` to any page for Markdown; the index is `https://developers.hyp.co.il/llms.txt`; the docs also have an MCP server.
- Test cards: the docs' "testing environments" page lists a shared success card and a failure card (the failure card returns `CCode=4`). Keep amounts low (about 10 ILS); Hyp's account manager also said a real card simulates a failure on a test terminal.
- Back office (Hyp portal): manual charges, payment links by SMS or email (switch the feature on under Hyp Market first), the default document type under Settings.

## Scars & gotchas

- **A same-day deal is cancelled, not refunded, and the plugin only refunds** - Hyp's docs: until the day's deals are sent to the card company a deal is cancelled (`CancelTrans`, or the portal's "ביטול עסקאות אשראי"), free of commission; the portal says until 23:00, the docs say 22:00. After that `CancelTrans` answers `CCode=920` (verified the next morning) and only a refund (`zikoyAPI`) works. Plugin 2.2.14 only sends `zikoyAPI`, so a store that cancels orders on the day needs its own cancel-then-refund code or a by-hand routine.

- **Refunds cannot be proven on a test terminal** - Refunding the docs' shared test card was refused with `CCode=4` (Shva: transaction not approved) both on the payment day and the next morning, after transmission. Prove the refund path with one small real charge on the production terminal.

- **The portal cancels with one click and tells WooCommerce nothing** - "ביטול" on the cancel screen voided the deal at once: no confirmation, no refund password. The WooCommerce order stayed "processing" with nothing refunded, so mark it by hand ("Refund manually") or the books and the store disagree.

- **Hebrew gershayim (״) turn into `?` at Hyp** - A billing company name ending in "בע״מ" (Ltd.) showed as "בע?מ" on every deal in the portal (the Windows-1255 path again). Expect it on Hyp's invoices for company names.

- **Point the terminal's return address at the plugin: `/?wc-api=WC_Gateway_Yaadpay`** - Plugin 2.2.14 sends no return URL with the payment request; its settings page prints this address "for both the failure and success urls". In the portal: הגדרות, "דף תשלום ו-API", "הפנייה לאחר עסקה", "לינק מותאם אישית" (form fields `GoodAnswerUrl`, `BadAnswerUrl`). A site behind HTTP basic auth still gets the return, because it is the buyer's browser that comes back.

- **Keep failed payments on Hyp's page (the default "הצגת השגיאה בדף התשלום")** - With the failure address pointed at the plugin, a declined card landed on a bare English WordPress error page ("Payment failure, please try again or contact the store administrator") with no reason and no order note; the cart was kept. With the default, Hyp shows "תשובת חברת האשראי: העסקה לא אושרה. נסה שנית" and the buyer retries on the same page; the second card completed the same order.

- **The plugin checks the return itself; it never calls `VERIFY`** - HMAC-SHA256 of `Id, CCode, Amount, ACode, Order, Fild1, Fild2, Fild3` with the API key, compared to `Sign`; a mismatch stops with "signature mismatch". Paid deal ids go to `_yaadpay_processed_ids` against replays and the whole return to order meta `yaad_credit_card_payment`; WooCommerce's transaction ID stays empty. The new portal design has no "verify by signature" switch, and the returns carried `Sign` anyway. "Enable HPOS" is hard-coded on in 2.2.14 (`$this->hpos = "yes"`).

- **Return parameters come back in Windows-1255** - `Fild1`, `street`, `city` and `errMsg` arrived percent-encoded in cp1255 although the request sent `UTF8=True`. Decode them before showing or logging.

- **Three portal settings add friction on the payment page** - reCAPTCHA "תמיד" puts a captcha screen before every payment page (the other option shows it only on suspicious activity); "הוספת תנאי שימוש - לינק לתקנון" adds a mandatory terms checkbox, a second one when the store's checkout already asks; the ID number is a required field by default ("שדות למילוי").

- **Portal quirks** - It logs out after a few idle minutes ("תוקף הסיסמה שלך פג, אנא התחבר שנית"). "יצירת פרמטר מאובטח" makes a new PassP, and "שמירת הגדרות" stores whatever PassP the form holds at that moment. A test terminal does not always start with `00100` as the docs say; the portal marks it with an orange "מסוף טסט" badge. The test terminal email links to an old developers article (`yaadpay.yaad.net/developers/article.php?id=84`) that now redirects to Hyp's home page: use the GitBook docs.

- **The WooCommerce plugin is listed under the old name** - wordpress.org slug `yaad-sarig-payment-gateway-for-wc` ("Yaad Sarig Payment Gateway For WC"). Version 2.2.14: tested with WordPress 7.1, HPOS declared (`custom_order_tables`), iframe or redirect mode, Apple Pay inside the iframe, Hyp Invoice, J5 postponed charges. About 2,000 installs, rated 68% from 5 reviews.

- **Classic checkout only** - 2.2.14 registers no block checkout payment method (no `AbstractPaymentMethodType`, no `cart_checkout_blocks` declaration). A store on the block checkout needs the classic shortcode or Elementor's checkout widget first. Checked in the plugin's code from the wordpress.org zip, not installed.

- **Prefer the redirect mode on stores with Instagram or Facebook traffic** - Card iframes inside in-app browsers are where iPhone payments fail (see `gobit.md`, in-app browsers); the redirect puts the card form on Hyp's own page. In iframe mode Google Pay needs `allow="payment"` and `allowpaymentrequest` on the iframe.

- **No test terminal before the service agreement is signed** - The merchant has to sign Hyp's service agreement first (per Hyp's account manager). Get the signature before planning any development time.

- **Invoicing is on by default** - Hyp Invoice (formerly EZcount) issues a tax invoice-receipt for every successful transaction, refunds, cancellations and payouts included, with no API call. The customer gets it only with `SendHesh=True` (email, needs `email`) or `sendHeshSMS=True` (SMS package, needs `cell`). If the old gateway or an accounting app also issues documents, customers get two.

- **Validate the redirect with `VERIFY`** - Send `Sign=True` in the payment page request and keep "verification by signature" on in the terminal settings, then call `https://pay.hyp.co.il/p/?action=APISign&What=VERIFY&Masof=...&KEY=...&PassP=...` with every parameter from the redirect, `Sign` included. `CCode=0` means the transaction is real.

## Conclusions / best practices

- Order of a switch: the signed agreement, the test terminal, the plugin on a staging copy in redirect mode, the store's own decline and coupon handling ported from the old gateway, the document settings, then the live switch after a backup of the old gateway's history.
