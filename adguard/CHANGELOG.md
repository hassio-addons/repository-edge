# Changelog since v6.3.2
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#776)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 🐛 Make the block host options work again (#775) 
- ✅ Test what AdGuard Home does with its options (#774) 
- 👷 Check and format everything with prek (#773) 
- ♻️ Use the shared stop script of the base image (#772) 
- ♻️ Use the same NGINX setup as the other apps (#771) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#769)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#770)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- ✨ Check logins over the socket of the Supervisor (#768) 
- 🐛 Fix and update the NGINX configuration (#767) 
- 📚 Update our standard files (#766)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#765)

* 🔒 Lock the actions our workflows use

Nothing changes in the app itself, so merging this does not have to publish it again: [skip ci]

* Run the checks of the pull request 
- ⬆️ Move to version 6 of our workflows (#764) 
- Add Hebrew translations for block host settings (#731)

* Add Hebrew translations for block host settings

Added translations for safe browsing and parental control block hosts in Hebrew.

* 🌎 Separate the two sentences

---------

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- Use faster health checks during startup (#747)

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#763)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 🐛 Answer DNS right after installing (#762)

The starter configuration did not say which version of the format it is in, so AdGuard Home converted it from its oldest one. That dropped the addresses this app collected, leaving it listening on localhost only until the first restart. 
- ⬆️ Update AdguardTeam/AdGuardHome to v1 (#749)

* ⬆️ Update AdguardTeam/AdGuardHome to v1

* 🚑 Start AdGuard Home 1.0 on the right address

AdGuard Home 1.0 ignores the --host and --port options. New installs would show its web interface to the whole network on port 3000, without a login, and not in Home Assistant. The --web-addr option replaces both.

It also dropped API calls the AdGuard Home integration used before Home Assistant 2026.11.0, so that is now the minimum version.

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#761)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#760)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for base image v22 (Alpine 3.25)

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 (#759)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 (#757)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#756)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#755)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#753)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#751)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#750)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.7-r0 (#748)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#744) 
