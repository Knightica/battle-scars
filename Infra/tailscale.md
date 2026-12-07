# Tailscale

**Use for:** A private mesh between your own machines, plus Funnel, which exposes a single local path to the internet (e.g. a webhook receiver).
**Status:** Active

## Setup & access

- macOS app from the App Store; the CLI is `/Applications/Tailscale.app/Contents/MacOS/Tailscale` unless "Add tailscale to PATH" is ticked in the app (per Mac).
- Funnel is path-scoped: `tailscale funnel --bg --set-path /webhook http://127.0.0.1:8787/webhook` exposes only that path on `https://<node>.<tailnet>.ts.net`.

## Scars & gotchas

- **`tailscale funnel` over SSH hangs silently when Funnel is not enabled in the tailnet** - It waits for an admin to approve and prints the enable URL (`https://login.tailscale.com/f/funnel?node=...`) only to a TTY. Run it under `script -q /tmp/out.txt <cmd>` with a timeout to capture the URL; one click on it enables HTTPS certs and the Funnel node attribute, then rerun. The CLI cannot change tailnet policy.

- **A shared office or coworking Wi-Fi can be symmetric NAT, which forces DERP for peers outside the LAN** - `tailscale netcheck` shows `MappingVariesByDestIP: true` and no port mapping. A peer outside that LAN (e.g. on a phone hotspot) only reaches a node there through DERP (`ams`, ~170 ms). Same LAN goes direct (23 ms). Check with `tailscale ping <host>`: `via DERP(...)` vs `via <lan-ip>:41641`.

- **One Tailscale per Mac, shared by every macOS user on it** - A second user cannot run their own tailnet on the same machine, and their session rides the owner's tailnet. Separate people with a tag and one-way ACLs (owner's devices reach `tag:<person>`; the tag reaches only what it needs), not with separate accounts.

- **The macOS GUI app's `Tailscale up --auth-key=...` prints nothing and waits** - It waits until the VPN / network extension is allowed in System Settings, then joins. Do not sign in through the app when joining with a tagged key (that joins as the user, with full access).

- **A restricted device is a tagged, single-use, 1-day auth key plus one grant** - Add a `tagOwners` entry and one grant (`tag:x -> host tcp:22`), with policy `tests` so a bad rule refuses to save. User-owned devices keep `autogroup:member -> *`; Funnel `nodeAttrs` and the default `ssh` block must be carried over when replacing the default policy.

## Conclusions / best practices

- Bind the local service to 127.0.0.1 and let Funnel proxy one path; verify signatures in the service, since Funnel is public.
