# Amazon Seller Central

**Use for:** Client Amazon marketplace sales data, Amazon Ads (Sponsored Products / Brands / Display) performance, payments and fees.
**Status:** Active (read-only, manual exports)

## Setup & access

- A client staff user sees only what the account owner grants under Settings > User Permissions. Ask for View on: Business Reports + Sales Summary, Payments, Advertising. Optional: Develop apps (for SP-API).
- SP-API needs a developer profile (Seller Central > Apps and Services > Develop Apps, `sellercentral.amazon.com/sellingpartner/developerconsole`), private developer, roles Selling Partner Insights + Finance and Accounting. Amazon approves it in hours to days. Only the primary user or an admin can create it. For a few pulls, manual CSV exports beat building an SP-API integration.
- Amazon Ads lives on a separate host: `advertising.amazon.com/cm/campaigns`. Export from Campaign Manager with the date range set to Lifetime.

## Scars & gotchas

- **Business Reports needs its own permission** - A user who can log in and see the home page got "Access Required" on `sellercentral.amazon.com/business-reports` ("Reports > Business Reports, Sales Summary"). The home tiles show `--` for Today's Global Sales and Proceeds when the user lacks it, a quick tell.

- **Total sales without Business Reports: the Sales Dashboard export** - It is "Marketplace total, Both (Amazon and seller)" with monthly ordered product sales for this year and last year. Use it to confirm scope before trusting other exports.

- **"All reports" menu > Custom analytics / KPI Chart use Vendor-style column names (Glance views, Shipped revenue, Ordered revenue)** - They are still Seller Central totals, not Vendor Central and not the Amazon Business (B2B) slice. Don't infer the account type from the column names; check the URL host (sellercentral vs vendorcentral).

- **"Amazon generated reports" is not Business Reports** - It is an empty archive unless Amazon pushed reports; go to `/business-reports` directly.

- **Custom analytics xlsx has shared-string cells with no value** - A stdlib zip/XML parser must guard `<v>` being empty; openpyxl and pandas may not be installed.

- **Campaigns marked ENABLED can be dead** - ENABLED campaigns can have end dates in the past (0 impressions). Read `Campaign end date`, not `State`.

- **Seller Central blocks automated fetches from an Israeli IP fast (amazon.com product pages too)** - Plan on the client exporting, or log in once in a headed Playwright window.

## Conclusions / best practices

- Ask the client for the three exports at once: Sales and Traffic by Date (monthly, 24 months), Payments > Transaction (12 months, fees and payout), Ads Campaign Manager (Lifetime).
- Report Amazon revenue as ordered product sales before fees, and label it so. Net income needs the Payments report.
