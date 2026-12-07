# Bank of Israel exchange rates (שער יציג)

**Use for:** Converting foreign-currency invoices (USD SaaS and similar) to ILS at the official representative rate of the invoice date
**Status:** Active

## Setup & access

- No key, no auth. Daily series via SDMX: `GET https://edge.boi.gov.il/FusionEdgeServer/sdmx/v2/data/dataflow/BOI.STATISTICS/EXR/1.0/RER_<CUR>_ILS?startperiod=YYYY-MM-DD&endperiod=YYYY-MM-DD&format=csv`
- CSV columns include `TIME_PERIOD`, `OBS_VALUE`, `UNIT_MULT`. One row per business day.

## Scars & gotchas

- **`PublicApi/GetExchangeRate?key=USD&asOfDate=...` ignores the date and returns only the current rate** - Use the SDMX series for a historical date.

- **No rate on weekends and holidays** - Weekends and holidays have no row. Query a window ending on the invoice date (two weeks back is plenty) and take the last observation on or before it, i.e. the last rate published before the document date.

- **Honour `UNIT_MULT`** - For currencies quoted per 10 or 100 units (JPY and similar): rate = `OBS_VALUE / 10^UNIT_MULT`.

## Conclusions / best practices

- The representative rate of the document date is what the accountant uses, so book foreign invoices with it and store the rate next to the amount.
