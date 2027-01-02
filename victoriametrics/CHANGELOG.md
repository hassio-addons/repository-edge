# Changelog since v0.5.0
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#62)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Back up while running, using a VictoriaMetrics snapshot (#32)

* Back up while running, using a VictoriaMetrics snapshot

The app used to be backed up cold: Home Assistant stopped it for the
duration of every backup. Anything pushed to it in that time is lost, since
the InfluxDB integration does not buffer writes. On a 2 GB database that was
about 2.5 minutes per backup, and 1393 dropped events in one observed run.

Back up hot instead. Right before a backup, a pre-backup command flushes
pending data, asks VictoriaMetrics for an instant snapshot and turns it
into a self-contained copy made of hard links (the snapshot itself is only
a set of links into the live data, so it cannot be backed up as it is). The
live data is excluded from the backup, and the copy is removed again after
it. When the app is restored, the copy is moved into place before
VictoriaMetrics starts.

Backups made by earlier versions can still be restored, as they hold the
live data.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01WYE2nxxK39a4kLJfwpS2ow

* Address review: keep other snapshots, include legacy index, safer restore order

- vm-backup-pre only deletes the snapshot it made itself instead of
  calling /snapshot/delete_all
- also copy the legacy indexdb of databases created by old versions
- vm-restore moves data last so an interrupted restore is repeated
- DOCS.md: soften the disk space statement

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01WYE2nxxK39a4kLJfwpS2ow

* Support stopped apps and the latest VictoriaMetrics

* Remove the default backup mode

---------

Co-authored-by: Claude Sonnet 5.5 <noreply@anthropic.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- Cache successful Supervisor auth checks in nginx (#33)

* Cache successful Supervisor auth checks in nginx

Fixes hassio-addons/app-victoriametrics#28

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01WYE2nxvkn9qwrNPdP8KfgL

* Enable proxy buffering for cached Supervisor auth location

proxy_params.conf sets proxy_buffering off for the whole server, which
nginx inherits into /authentication. nginx does not store unbuffered
responses in the proxy cache, so the auth cache would never be filled.
Buffering the tiny auth response is harmless; query streaming in
location / stays unbuffered.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01WYE2nvorV8EPfYtELpn4XM

* Keep the auth cache in memory and shorten it to one minute

The cache key is the Authorization header, which carries the password
in reusable form. Move the cache to /dev/shm so it is never written to
the container's disk, and cut the validity from 5 minutes to 1 minute
(inactive entries are purged after 1 minute as well). That still avoids
nearly all Core password checks for a client writing every second and
limits how long a changed or removed login keeps working.

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01WYE2nvorV8EPfYtELpn4XM

* Keep the login cache off the disk, and document it

---------

Co-authored-by: Claude <noreply@anthropic.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- 👷 Check and format everything with prek (#61) 
- Add option to set the flush interval (#48)

VictoriaMetrics forces its in-memory data to disk every 5 seconds by
default, which adds up to a lot of small writes on flash storage. The new
optional flush_interval option passes -inmemoryDataFlushInterval, so it can
be raised, at the price of losing more of the newest metrics after a crash
or power cut. Leaving it empty keeps the default.

Co-authored-by: Claude Code <noreply@anthropic.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ♻️ Use the shared stop script of the base image (#60) 
- ♻️ Use the same NGINX setup as the other apps (#59) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#57)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#58)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- ✨ Check logins over the socket of the Supervisor (#56) 
- 🐛 Fix and update the NGINX configuration (#55) 
- 📚 Update our standard files (#54)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#53)

* 🔒 Lock the actions our workflows use

Nothing changes in the app itself, so merging this does not have to publish it again: [skip ci]

* Run the checks of the pull request 
- ⬆️ Move to version 6 of our workflows (#51) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#50)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#49)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update VictoriaMetrics/VictoriaMetrics to v1.159.0 (#45)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#47)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for base image v22 (Alpine 3.25)

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 (#46)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 (#44)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#43)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#42)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update VictoriaMetrics/VictoriaMetrics to v1.157.0 (#38)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#41)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#40)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#39)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.7-r0 (#36)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#35)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update VictoriaMetrics/VictoriaMetrics to v1.156.0 (#34) 
- ⬆️ Update VictoriaMetrics/VictoriaMetrics to v1.155.0 (#30) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.10 (#31)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
