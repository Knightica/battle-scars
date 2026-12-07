# Google Search Console (GSC)

**Use for:** Organic search queries, indexing status, crawl errors.
**Status:** Active

## Setup & access

- Read access: a service account with domain-wide delegation and the `webmasters.readonly` scope, impersonating a user who owns the `sc-domain:` property.

## Scars & gotchas

- **The indexing (Pages) report is not in the API: find the affected URLs with URL Inspection** - The "New reasons prevent pages from being indexed" email names only the reasons (404, other 4xx), not the URLs, and there is no API endpoint for the report. Build a candidate list (sitemap, `searchAnalytics` pages, internal links from a quick crawl, any endpoint the JS calls), then call `POST https://searchconsole.googleapis.com/v1/urlInspection/index:inspect` with `{"inspectionUrl": "<url>", "siteUrl": "sc-domain:example.com"}` on each. `coverageState` gives the exact reason and `referringUrls` shows where Google found the URL.

- **Googlebot crawls `fetch()` endpoints it finds in page JS: POST-only endpoints show up as "Blocked due to other 4xx"** - `/api/contact` (a Netlify function behind a redirect, POST only) was discovered from the contact form's script and fetched with GET, returning 405. Harmless but it raises a GSC alert. Add `Disallow: /api/` (or wherever the endpoints live) to robots.txt on day one.

## Conclusions / best practices

- The indexing-report email names reasons, not URLs: resolve it with URL Inspection on a candidate list, not by waiting for an API endpoint that does not exist.
- Keep POST-only endpoints out of the crawl: `Disallow: /api/` (or wherever the endpoints live) in robots.txt from day one.
