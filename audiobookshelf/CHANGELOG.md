# Changelog since v0.2.2
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#53)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#52) 
- ♻️ Use the shared stop script of the base image (#51) 
- ♻️ Use the same NGINX setup as the other apps (#50) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#49)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#48)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- 🐛 Fix and update the NGINX configuration (#47) 
- 📚 Update our standard files (#46)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#45)

* 🔒 Lock the actions our workflows use

Nothing changes in the app itself, so merging this does not have to publish it again: [skip ci]

* Run the checks of the pull request 
- ⬆️ Move to version 6 of our workflows (#44) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#43)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Fix audio streams being cut off for slow clients (#41)

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update advplyr/audiobookshelf to v3 (#38)

* ⬆️ Update advplyr/audiobookshelf to v3

* ✨ Move to the new web client of Audiobookshelf 3

Audiobookshelf 3 comes with a completely new web client, which only works from the one address it is set up for. The published port and Ingress now each have a copy of their own, that share a single server.

- Set up the client for Ingress when the app starts, with the script it comes with
- Keep the session cookies to the Ingress path of this app
- Make the server work on Node.js 26

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update advplyr/audiobookshelf to v2.39.0 (#24)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#42)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#37)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* Update Alpine package pins for base image 22 (Alpine 3.25)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

* 🐛 Fix startup crash on Node 26

buffer-equal-constant-time still relies on SlowBuffer, which Node 26 removed. Patch both copies in the image and load them during the build, so a regression fails there instead of at startup.

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 (#35)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nodejs to v24.24.0-r0 (#36)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3 to v3.14.11-r0 (#34)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 (#33)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/ffmpeg to v8.1.4-r0 (#32)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#31)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#30)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#29)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#28)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#27)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3 to v3.14.10-r2 (#26)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.7-r0 (#25)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nodejs to v24.22.3-r0 (#23) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#22)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nodejs to v24.22.1-r1 (#21) 
- ⬆️ Update alpine_3_24/python3 to v3.14.10-r1 (#20)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.10 (#19)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/ffmpeg to v8.1.3-r0 (#18) 
