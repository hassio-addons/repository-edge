# Changelog since v0.28.3
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.7.1 (#495)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#494) 
- ✨ Add a health check (#487)

* feat: add Supervisor watchdog healthcheck URL

Add a watchdog URL pointing to Vaultwarden's /alive endpoint so
Supervisor verifies the app and database are responsive, not just
that the container is running.

* Merge main, and use the health check of Vaultwarden

---------

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- feat: exclude icon_cache and tmp from HA backups (#488)

Exclude Vaultwarden's regenerable icon cache and temporary upload
directory from Home Assistant backups. 
- Align runtime dependencies with official Vaultwarden image (#486)

- Replace libmariadb-dev-compat with libmariadb3 to match the official image (libmariadb3 is the runtime dependency since Vaultwarden 1.35.0)
- Remove unused sqlite3 package (removed from official images in Vaultwarden 1.21.0; SQLite backups use VACUUM INTO) 
- ♻️ Use the shared stop script of the base image (#493) 
- ♻️ Use the same NGINX setup as the other apps (#492) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.7.0 (#491)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#490)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- 🔧 Update the NGINX configuration (#485) 
- 📚 Update our standard files (#484)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#483)

* 🔒 Lock the actions our workflows use

Nothing changes in the app itself, so merging this does not have to publish it again: [skip ci]

* Run the checks of the pull request 
- ⬆️ Move to version 6 of our workflows (#481) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#480)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update vaultwarden/server Docker tag to v1.38.0 (#477)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.6.0 (#474)

* ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.6.0

* ⬆️ Update Debian packages for base image v9.6.0

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update libmariadb-dev-compat to v1:11.8.9+ds-0+deb13u1 (#471)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update libpq5 to v17.12-0+deb13u1 (#472)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.2 (#469) 
- ⬆️ Update vaultwarden/server Docker tag to v1.37.5 (#468) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.1 (#465)

Co-authored-by: frenck <195327+frenck@users.noreply.github.com>
Co-authored-by: copilot-swe-agent[bot] <198982749+Copilot@users.noreply.github.com> 
- ⬆️ Update hassio-addons/workflows action to v5 (#466) 
