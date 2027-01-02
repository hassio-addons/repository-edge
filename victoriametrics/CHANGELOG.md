# Changelog since v0.5.0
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
