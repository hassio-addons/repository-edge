# Changelog since v0.8.3
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#189)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 🎨 Use four spaces in the Dockerfile (#188) 
- 👷 Check and format everything with prek (#187) 
- ♻️ Use the shared stop script of the base image (#186) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#176)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ♻️ Use the same NGINX setup as the other apps (#185) 
- 🐛 Fix and update the NGINX configuration (#184) 
- 📚 Update our standard files (#183)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#182) 
- ⬆️ Move to version 6 of our workflows (#180) 
- 🐛 Fix ingress Web UI loading Home Assistant instead of SABnzbd (#158)

* 🐛 Fix ingress Web UI loading Home Assistant instead of SABnzbd

SABnzbd 4.4.0 changed the default url_base from /sabnzbd to empty, so
installs created since then serve the UI at / only. Ingress requests
/sabnzbd/, SABnzbd answers 404, and its 404 page navigates the iframe to
the Home Assistant origin.

Seed url_base = /sabnzbd on first run, and repair an existing empty
url_base once on start. Any explicitly set value is left alone.

Fixes #142

Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>

* 🐛 Follow redirects and links properly in Ingress

SABnzbd 5.2 redirects addresses with a trailing slash to one that includes the host, which was left as it is. Links to sabnzbd.org were rewritten as if they were part of the app.

---------

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- 🔥 Remove par2cmdline-turbo (#179)

SABnzbd has its own par2 support built in since version 5.2, and does not use the separate program anymore. That also goes for what was only needed to build it. 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#178)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update sabnzbd/sabnzbd to v5.2.1 (#177)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_25/musl-dev to v1.2.6-r9 (#175)

* ⬆️ Update alpine_3_25/musl-dev to v1.2.6-r9

* ⬆️ Update base image to v22.0.1

The newer musl-dev only installs next to the matching musl, which ships with this base image.

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update sabnzbd/sabnzbd to v5.2.0 (#173)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#174)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for Alpine 3.25

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> 
- ⬆️ Update alpine_3_24/python3-dev to v3.14.11-r0 (#171)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 (#172)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 (#169)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#168)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#167)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#166)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#164)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#165)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3-dev to v3.14.10-r2 (#163)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3 to v3.14.10-r2 (#162)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/py3-pip to v26.1.2-r1 (#161)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.7-r0 (#160)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#159)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3 to v3.14.10-r1 (#156) 
- ⬆️ Update alpine_3_24/python3-dev to v3.14.10-r1 (#157) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.10 (#155)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.6-r0 (#154) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.9 (#152) 
- ⬆️ Update hassio-addons/workflows action to v5 (#153) 
- ⬆️ Update alpine_3_24/musl-dev to v1.2.6-r3 (#151) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.8 (#150) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.7 (#149) 
- ⬆️ Update alpine_3_24/python3 to v3.14.8-r0 (#147) 
- ⬆️ Update alpine_3_24/python3-dev to v3.14.8-r0 (#148) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.6 (#146) 
- Migrate the user bundle to /etc/s6-overlay/user-bundles.d (#145) 
