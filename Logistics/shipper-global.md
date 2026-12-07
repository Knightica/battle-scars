# Shipper Global (multi-carrier shipping, Israel)

**Use for:** Booking Israel Post (and other carriers) shipments with label, pickup and tracking from an order system.
**Status:** Active

## Setup & access

- Docs: https://api.shipper-global.com/docs (Redoc). The raw OpenAPI spec is at `https://api.shipper-global.com/storage/api-doc/api-v1.json`; read that instead of the rendered page. Base `https://api.shipper-global.com/api/v1`, `Authorization: Bearer <token>`. Tokens are made at shipper-global.com/profile.
- Flow: `POST /shipments` (returns `rates`), `POST /shipments/{id}/chosen-rate` (`rate_id`), `GET /shipments/{id}/pickup-calendar` (slots), `POST /transactions` (`rate_id`, `pickup_ready_time`, `pickup_close_time`, `pickup_instructions` all required), `GET /transactions/{id}/events` (tracking).
- Responses wrap in `data`; the list endpoint is `data.collection` plus `data.meta`.

## Scars & gotchas

- **The spec has no documented place for recipient name and phone, but `POST /shipments` takes them** - The spec types `address_from`/`address_to` as a rate-only address; sending the full `ShipmentAddressRule` fields (first/last name, phone, email, street_2) works and they are stored on the shipment (verified with a draft).

- **Phones must be international** - A local-format number with a leading `0` fails with 400 "invalid international format" on both addresses; send `+972...` (country code, no leading `0`).

- **Pickup calendar needs a chosen rate first** (404 "Shipment chosen rate object not found"), and its timeslots are bare times (`10:00:00`) per `date` with a `timezone_offset`. `POST /transactions` wants full date-times, so build `YYYY-MM-DDT10:00:00+03:00` from the date, the time and the offset.

- **Creating a shipment and choosing a rate cost nothing; only `POST /transactions` books and charges** - Domestic rates seen: Israel Post about 34 ILS, Express Domestic about 100 ILS (0.1 kg mailer, within one city).

- **Israel Post requires the city and street in Hebrew** - `POST /transactions` with an English address (`Tel Aviv-Jaffa`, `Rehov <Street> <n>`) failed with 500 "Israel Post requires the address in Hebrew. Please enter the city and street in Hebrew." (`details.address_to.city_name`). The same shipment booked once the city and street were Hebrew (`תל אביב - יפו`, `<רחוב> <n>`). The spec says city and street must be Latin, but that is not enforced: the API accepts Hebrew, and Israel Post demands it. Shoppers often type Israeli addresses in English, so convert before booking. The official street list on data.gov.il (`datastore_search`, resource `9ad3862c-8391-4b2f-84a4-2d4c68625f4b`, fields `שם_ישוב`, `שם_רחוב`) confirms a Hebrew street exists in a city.

- **`pickup_instructions` must not be empty** - `""` fails with 400 "The pickup instructions field is required." To see every validation error without booking, probe with `rate_id: ""`: the 400 lists all fields at once.

- **The account needs a default card before the API can book** - `POST /transactions` returned 403 "Customer has no default payment method." while web-app bookings had worked (they pay at checkout). Per the spec, the profile also needs a complete default billing address. Once a default card was set, the booking was charged at once (`payments[].status: COMPLETED`).

- **Israel Post pickup is far out; Express is next day** - For one store, Israel Post's calendar had a single real slot (a two-hour window) more than a week away, while Express Domestic (about 100 ILS) offered the next day. Decide with the client between waiting, Express, or dropping parcels at the post office. Draft shipments (no transaction) cost nothing and do not show in `GET /shipments`, only booked ones do.

- **Bookings can be async** - A transaction returns `CARRIER_WAITING` with no label or tracking; only `SUCCESS` carries `tracking_number` and `label_url`. Plan for polling before auto-fulfilling.

- **`customs_declaration` (`currency`, `items`) is required even for domestic shipments** - an empty `items` array is what domestic web-app shipments hold.

## Conclusions / best practices

- Copy parcel defaults and the sender address from an existing shipment in the client's account (`GET /shipments`) instead of asking.
