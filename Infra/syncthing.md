# Syncthing

**Use for:** Keeping one folder tree identical between two Macs (a laptop and an always-on Mac).
**Status:** Active

## Setup & access

- Status: `curl -H "X-API-Key: $K" http://127.0.0.1:8384/rest/db/status?folder=<folder-id>` (state, needFiles, pullErrors), with the API key from `~/Library/Application Support/Syncthing/config.xml`. Errors: `/rest/folder/errors?folder=<folder-id>`. Force a rescan: `POST /rest/db/scan?folder=<folder-id>`.
- `.stignore` skips node_modules, .next, dist, build, .venv, caches and logs, so build artifacts stay per machine.

## Scars & gotchas

- **A renamed or moved folder is left behind on the peer if it still holds ignored files** - The peer copies everything to the new path but reports `delete dir: directory has been deleted on a remote device but contains ignored files` and keeps the old folder (node_modules, dist, __pycache__). Fix: on the peer, move the ignored dirs into the new path (saves a reinstall) and delete the old folder.

- **Editing files on one Mac while the other is mid-move creates `*.sync-conflict-<date>-<device>.*` copies** - Better: do the same `mv` on both machines at once (Syncthing sees identical state, zero errors), and only then edit paths. Diff the conflict copies against the originals before deleting them.

- **New files can sit unsynced until the next scan** - If a file must reach the peer now, trigger `POST /rest/db/scan`.

- **The v2 REST API needs the API key or a session with a CSRF token** - Basic auth with the GUI user and password returns `403 CSRF Error`. Use `X-API-Key` from `config.xml`. Running a second instance for another macOS user on one Mac works: `syncthing generate --home=... --gui-user --gui-password=- --no-port-probing`, then GUI `127.0.0.1:8385` and listen `tcp/quic :22001`, as a LaunchDaemon with `UserName` so it runs without that user logged in.

- **Pairing a device you have no shell on needs the receiving side to act in its own GUI** - The receiving side must click Add Device, then Add folder; nothing is accepted automatically. Its device ID can be read without asking from any LAN peer's `GET /rest/system/discovery` (match by LAN IP; other devices on the LAN show up too).

- **`.stignore` is never synced** - Set the same ignore patterns on every end. In the GUI they can only be entered after the folder is created (tick the box, Save, then the patterns box opens).

- **A folder accepted onto a path that already holds data starts uploading it at once** - 9.6 GB in one case. Check Local State before Resume.

- **`.git` folders sync too, so run git on one machine only** - A `.stignore` that does not ignore `.git` carries a repo's history to the peer by Syncthing. Running `git pull` on the peer as well raced the sync: it left `index.sync-conflict-*`, `HEAD.sync-conflict-*` and `logs/refs/heads/main.sync-conflict-*` copies on both ends, and the laptop's index came back stale (`git status` showed `MM` on files identical to HEAD). Fix: when `git diff HEAD` is empty, `git reset -q` rewrites only the index. Commit and push from one machine and let Syncthing carry files and history to the other; scripts run there pick up the change on their own.

- **Adding a second shared folder is one REST call per Mac** - `POST /rest/config/folders`, same folder id, both device ids. Make both sides identical first (copy the newer side over with `rsync -a`) so the first scan makes no conflict copies. A change took about 14 s each way.

## Conclusions / best practices

- For any folder rename inside a synced tree, also update everything that stores the absolute path on both Macs: launchd plists, and per-project state of tools that key by path (Claude Code's session folders and config, for one).
