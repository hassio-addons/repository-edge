# Changelog since v0.2.0
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#47)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#46) 
- ⬆️ Update @actual-app/sync-server to v27 (#45)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 🔒 Install from a lock file and verify npm signatures (#44) 
- ♻️ Use the shared stop script of the base image (#42) 
- ♻️ Use the same NGINX setup as the other apps (#41) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#40)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#39)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- 🔧 Update the NGINX configuration (#38) 
- 📚 Update our standard files (#37)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#36)

* 🔒 Lock the actions our workflows use

Nothing changes in the app itself, so merging this does not have to publish it again: [skip ci]

* Run the checks of the pull request 
- ⬆️ Move to version 6 of our workflows (#35) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#34)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update @actual-app/sync-server to v26.12.0 (#18)

* ⬆️ Update @actual-app/sync-server to v26.12.0

* 🔨 Update the Ingress patch for Actual 26.12.0

Actual now ships a second storage engine next to the current one, which loads its WebAssembly build and seed files from the site root too. Both are pointed at the Ingress path, so the new engine also works from the sidebar.

Co-authored-by: PeterB-arch <202015777+PeterB-arch@users.noreply.github.com>
Co-authored-by: Angus Ireland <762026+angusi@users.noreply.github.com>

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev>
Co-authored-by: PeterB-arch <202015777+PeterB-arch@users.noreply.github.com>
Co-authored-by: Angus Ireland <762026+angusi@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#33)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#32)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for base image v22 (Alpine 3.25)

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 (#29)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nodejs to v24.24.0-r0 (#30)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3 to v3.14.11-r0 (#28)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 (#27)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#26)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#25)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#24)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#23)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#22)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3 to v3.14.10-r2 (#21)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.7-r0 (#20)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#19)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nodejs to v24.22.3-r0 (#17) 
- ⬆️ Update alpine_3_24/python3 to v3.14.10-r1 (#16)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.10 (#15)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
