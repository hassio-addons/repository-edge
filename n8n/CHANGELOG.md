# Changelog since v0.6.0
- ✅ Test what the app does with its options (#83) 
- 🐛 Put a changed or deleted credential back (#82) 
- 🐛 Start without any ready-made credentials (#81) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#80)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#79) 
- 🔒 Install from a lock file and verify npm signatures (#78) 
- ♻️ Use the shared stop script of the base image (#77) 
- ♻️ Use the same NGINX setup as the other apps (#76) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#75)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#74) 
- ⬆️ Update n8n to v2.50.24 (#73)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update n8n to v2.50.23 (#72)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 🐛 Fix and update the NGINX configuration (#71) 
- 📚 Update our standard files (#70)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#69) 
- ⬆️ Move to version 6 of our workflows (#68) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#67)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update n8n to v2.50.22 (#59)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#66)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#65)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for base image v22 (Alpine 3.25)

npm 12 skips install scripts unless told otherwise, which left n8n without its native modules. Allow them, load the essential ones during the build so it fails there instead of at startup, and override the Kafka client with a version that ships Node 26 binaries.

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update alpine_3_24/nodejs to v24.24.0-r0 (#64)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 (#63)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3 to v3.14.11-r0 (#62)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 (#61)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#58)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#57)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update n8n to v2.49.9 (#56)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update n8n to v2.49.8 (#55)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update n8n to v2.49.7 (#49)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#54)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#53)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#52)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3 to v3.14.10-r2 (#51)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.7-r0 (#50)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update n8n to v2.47.7 (#48)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update n8n to v2.47.5 (#47)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nodejs to v24.22.3-r0 (#46) 
- ⬆️ Update n8n to v2.47.4 (#45)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/git to v2.54.1-r0 (#44)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
