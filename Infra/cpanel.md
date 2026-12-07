# cPanel and JetBackup (inherited shared hosting)

**Use for:** Client sites we inherit on cPanel shared hosting, reached with the client's cPanel login. Pulling full backups out before a migration.
**Status:** Active (inherited)

**TL;DR:** Pull backups through JetBackup 5's own user API inside cPanel, and run the pull from a laptop: the host may refuse cPanel's port from a datacenter server.

## Setup & access

- cPanel listens on `https://<host>:2083`. Log in with `POST /login/?login_only=1` (form fields `user`, `pass`, `login_only=1`) and keep the session cookie; the JSON answer carries `security_token` (`/cpsessNNNN`), which prefixes every later URL. UAPI calls then work at `<base><token>/execute/<Module>/<function>`.

## Scars & gotchas

- **JetBackup 5 has a scriptable user API inside cPanel** - `POST <base><token>/frontend/jupiter/jetbackup5/api.live.php?v=<version>` with a JSON body `{"function": ..., ...}` and the header `X-Requested-With: XMLHttpRequest`. `listBackups` with `type=1` and one `contains` bit per call (1 config, 2 home dir, 4 databases, 16 cron, 32 DNS zone; the certificate comes in the same set) lists the snapshots; take the newest per bit. `addQueueItems` with `type=4` (download), `items=[<backup ids>]`, `files={}` queues one archive and returns a queue group id; poll `getQueueGroup` until `status` is 100 (above 100 means failed); `listDownloads` then lists the archive, fetched from `download.html?v=<version>&download_id=<id>` with the same cookie. The snapshots are the host's nightly ones (01:30 UTC on the host we used), so the data is as of last night: fine for a rehearsal, not for a cutover. A 1.6 GB store archive took 30 s to download.

- **The cPanel port can be closed to datacenter IPs** - From a cloud server in a datacenter, the host's cPanel port 2083 timed out, while port 443 on the same host answered and a laptop reached 2083 fine. Run the pull on the laptop and send the files up with rsync, which only sends what changed against an earlier copy. Do not copy the client's cPanel login onto the server to work around it.

## Conclusions / best practices

- Pull backups through JetBackup 5's own user API inside cPanel, from a laptop rather than a datacenter server. Treat the nightly snapshot as last night's data: enough for a rehearsal, not for a cutover.
