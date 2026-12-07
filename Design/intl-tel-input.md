# intl-tel-input

**Use for:** Phone fields on web forms (country picker, E.164 output, validation via its utils bundle).
**Status:** Active

## Setup & access

- CDN: `https://cdn.jsdelivr.net/npm/intl-tel-input@<v>/build/js/intlTelInput.min.js` plus the CSS, utils via `loadUtils: () => import('.../build/js/utils.js')`. Tested on v25.3.1 with `separateDialCode: true`, `strictMode: true` and utils loaded lazily from jsDelivr.
- One instance per input: `var iti = window.intlTelInput(el, {...})`. Get it back later with `window.intlTelInput.getInstance(el)`.

## Scars & gotchas

- **With `separateDialCode: true` the input's `value` holds only the national part** - For example `(201) 555-0123`, not `+12015550123`; the dial code lives in the widget. Any code that reads `el.value` or `form.elements.phone.value` (an abandon beacon, a draft autosave, an analytics event) ships a number without a country. Read E.164 through the instance: `intlTelInput.getInstance(el).getNumber()`, and the ISO-2 via `getSelectedCountryData().iso2`. Found when a form-abandon beacon delivered a lead to the CRM with no country code.

- **`getNumber()` needs the utils bundle to format** - Before it loads it returns the raw input with the dial code prepended. Keep `el.value` as a fallback, never as the primary.

## Conclusions / best practices

- Submit handlers and background beacons must read the phone through the same path (the instance), otherwise the two disagree and CRM dedup by phone misses.
