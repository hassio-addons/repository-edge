# Changelog since v0.24.1
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#675)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#674) 
- ♻️ Align default configuration with motionEye 0.44.0 (#673)

motion.conf:
- Remove show_advanced, which motionEye dropped in 2019
- Remove the reference to thread-1.conf, a file the app never shipped
- Replace webcontrol_html_output with webcontrol_interface 1, the
  motionEye default
- Add the lang option

motioneye.conf:
- Add list_media_timeout_telegram
- Update the SMB shares comment 
- ♻️ Use the shared stop script of the base image (#672) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#656)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ♻️ Use the same NGINX setup as the other apps (#671) 
- ✨ Use a renewed SSL certificate without a restart (#670)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- 🐛 Fix and update the NGINX configuration (#669) 
- 📚 Update our standard files (#668)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#667)

Nothing changes in the app itself, so merging this does not have to publish it again: [skip ci] 
- ⬆️ Move to version 6 of our workflows (#666) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#665)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#663)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for base image v22 (Alpine 3.25)

Uses base image 22.0.1, which is needed to install the build dependencies: Alpine 3.25 moved to a newer musl than the one in 22.0.0.

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update alpine_3_24/python3-dev to v3.14.11-r0 (#662)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/ffmpeg-libs to v8.1.4-r0 (#659)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/ffmpeg-dev to v8.1.4-r0 (#658)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/ffmpeg to v8.1.4-r0 (#657)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#655)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#654)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#650)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/py3-pip to v26.1.2-r1 (#651)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3-dev to v3.14.10-r2 (#653)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3 to v3.14.10-r2 (#652)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/git to v2.54.1-r0 (#649)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#648)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/rsync to v3.5.2-r1 (#647)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
