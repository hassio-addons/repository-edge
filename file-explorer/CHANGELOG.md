# Changelog since v0.1.0
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#35)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#34) 
- ✨ Add extra_sources option (#7)

File Browser works out the used and free space per source, so a drive
mounted inside one of the Home Assistant directories, such as media,
showed the size of the disk Home Assistant lives on. Listing it in
extra_sources makes it a source of its own, with its own size.

Co-authored-by: RJ-XY <rj-xy@redacted.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ♻️ Use the shared stop script of the base image (#33) 
- ♻️ Use the same NGINX setup as the other apps (#32) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#31)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#30)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- 🐛 Fix and update the NGINX configuration (#29) 
- 📚 Update our standard files (#28)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#27) 
- ⬆️ Move to version 6 of our workflows (#26) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#25)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update gtsteffaniak/filebrowser to v2 (#5)

* ⬆️ Update gtsteffaniak/filebrowser to v2

* 🔨 Prepare the app for File Browser 2

- Move to the new configuration format, without which it does not start
- Import the accounts, settings and shares from the old database once
- Pass on the real host and client address, which NGINX left out
- Keep the session cookie to the Ingress path of this app
- Tell users that existing API tokens have to be made again

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#24)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#23)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 (#21)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 (#20)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#19)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#18)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#17)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#16)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#15)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.7-r0 (#14)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#12)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.10 (#11)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update hassio-addons/workflows action to v5 (#10) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.9 (#9) 
- ⬆️ Update alpine_3_24/nginx to v1.30.6-r0 (#8) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.8 (#4)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update gtsteffaniak/filebrowser to v1.5.8-stable (#3)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.7 (#2)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
