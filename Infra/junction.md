# Junction (formerly Vital), wearables API

**Use for:** Garmin and Oura data for connected users (one link flow, daily pulls). Whoop is direct OAuth, not through Junction.
**Status:** Active (sandbox tier)

## Setup & access

- Dashboard: app.junction.com. Team API keys live in the team's own settings page (tabs General / API Keys / Branding), not under Org Config: that page only has org management keys, which do not work on the data API.
- Header: `x-vital-api-key: <key>`.

## Scars & gotchas

- **A Sandbox key only works on the sandbox host** - `https://api.sandbox.eu.junction.com`. The same key on `https://api.eu.junction.com` answers 401 `{"detail":"invalid token"}`, which looks like a bad key. Keep the base URL in env next to the key.

- **Sandbox works with real devices** - A real Garmin and Oura synced through Sandbox (50 users). Production needs a paid plan and a DPA; connected users do not carry over, so users reconnect after the switch.

- **Rotating the key** - Create the new key, set it on every host that uses it (Netlify sites, Trigger.dev prod), verify a sync, then delete the old one. Deleting first breaks every pull until the new key lands.

## Conclusions / best practices

- Store key and base URL together; verify with `GET /v2/user?limit=1` on the right host before rolling a key out.
