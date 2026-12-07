# Beecomm (ביקום)

**Use for:** Cloud POS for cafes, bars and restaurants: daily Z reports, item and payment reports as XLSX exports, scheduled report emails
**Status:** Active

## Setup & access

- No public API (nothing on beecomm.com or from support). Third parties integrate through Beecomm's partner channel (Restigo lists it).
- Back office exports (XLSX, per date range): דוחות קופה (daily Z: net ex VAT ex tips, service, VAT, all payments, Z total, cancellations, credits, discounts, diners, average), דוח פריטים (units and revenue per item with categories, cancellations, discounts, waste), דוח תשלומים (Visa, Mastercard, Amex, cash, credit accounts outside the Z, service), דוח הכנסות מפורט (daily totals). The items and payments reports default to a range, set the month explicitly.
- Scheduled emails from `noReply@beecommcloud.com`: "מייל יומי" early each morning and "מייל שבועי" on Sunday. HTML only, no attachment, but complete: sales gross and net, orders, average, 8-week comparison, payments by brand and cash and credit accounts, cash drawer and service, three shifts, revenue per hour, employee clock-ins with hours (cost per hour shows 0 until rates are set), exceptions, departments, top 10 items, targets, first and last bill, month-to-date table per Z day. This is the machine-readable feed for a daily dashboard.

## Scars & gotchas

- **Z report: 'הכנסות מחושבות בזד' excludes credit accounts (הקפה)** - All payments minus calculated = the month's credit-account sales; 'net ex VAT ex tips' is calculated / 1.18. Partner pricing on credit accounts comes from the account's price list, not discount lines, so the Z 'discounts' column stays tiny. The daily email lists credit customers by name, but some days print the total with no customer section. The BackOffice Orders export has order totals and item counts, no items or payment type.

- **Two accounts can export under the same branch name** - Exports from two different accounts can carry the same סניף name. Tell them apart by the Z (daily closing) sequence number and by typical ticket size.

- **"הכנסות כל התשלומים" minus "הכנסות מחושבות בזד" is the tips (service) gap** - About 5 percent in one bar. "הכנסות נטו ללא טיפים ומעמ" is the revenue line for a P&L. Credit accounts (הקפה) sit outside the Z in the payments report.

- **Tips default to cash on the Z** - Unless the setting is changed; the bookkeeper then sees a cash gap. Decide the tips route with the CPA before the first month close.

- **Monthly licence invoices come from the vendor's company via invoice-one.com** - A cloud licence plus add-ons, paid by the card on file.

- **Credit accounts (הקפה) by customer** - The daily email has a "לקוחות הקפה" section with name and amount per customer, but only that day's charges. For open balances use the back office "export all reports" Unified Report, sheet "לקוחות הקפה - יתרות". The BackOffice Orders export has no payment method, so it cannot separate credit-account sales.

- **Last night's numbers need no export** - The daily email (early morning, one per branch) carries that night's Z: sales with and without VAT, orders, discounts, cancellations, service, and revenue and orders per hour. Hourly figures include service (tips), so they sum to the payments total, not to sales. An all-day branch runs from morning: for a bounded period, sum its hours from the start time.

- **Daily emails skip days** - One branch's "מייל יומי" was missing for 8 of 27 days in a month. Each email's "הכנסות החודש" table lists every Z of the month so far (income with VAT, credit accounts excluded), so for month-to-date read the latest email instead of summing the ones that arrived.

- **Z report card columns and the brand split** - Column `אשראי` = Visa + Mastercard + Amex (also separate columns), already net of card refunds; cash (`מזומן`) and credit accounts (`הקפה`) are separate columns. The brand split was wrong once (Amex column inflated), so reconcile the card total against Isracard and Amex together, not per brand. The payments export (דוח תשלומים) only covers closed Zs: one pulled during an open event night missed that night.

- **Drinks inside paid packages show up as discounts** - When a package or ticket includes drinks, staff ring them at a 100% discount, so the Z's `ס.הנחות` total is their menu value with 0 income (one event's Z showed 0 income and thousands in discounts). An event whose drinks were never rung leaves its Z empty and the drinks must be estimated. Use the discount total to credit the bar with package drinks.

- **Reading the daily email for units per category** - The "מחלקות" table gives units and revenue incl. VAT per category for the day (sandwiches, salads, coffee), which answers "how many X a day" without an item export; partner price levels show no discount there either, so the average sits below the menu price (read menu prices off full-price days in the top 10). In the raw HTML every table cell starts with a stray `">`, strip it before reading numbers. A separate "מייל פריטים יומי" with every item exists per branch and has to be switched on per branch.
