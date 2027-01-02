# Changelog since v0.26.5
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#623)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 📚 Say app instead of add-on (#622) 
- 🔒 Install frontend packages from Grocy's own lock file (#621)

Use the yarn.lock that Grocy ships, so a wrong hash or an outdated lock file fails the build. Also check the registry signatures. 
- 👷 Check and format everything with prek (#620) 
- Implement native Home Assistant Ingress authentication (#544)

* Erase HTTP_REMOTE_USER header.

* Implement HA user forwarding.
Uses http_x_remote_user_name to get the name of the user that is logged into ingress.

* Add documentation for the ha_user option.

* Make ha_user default to false.

* Preserve boolean typing for ha_user.

Fixes tempio serialization.

---------

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- 🔥 Remove the hook_json option of the label printer, it never did anything (#618) 
- 🔥 Remove the option for opened products that Grocy no longer has (#619) 
- 🐛 Make the params option of the label printer work (#617) 
- 🐛 Make the culture option work again (#616) 
- 🐛 Fix signing in the Ingress user (#615) 
- ♻️ Use the shared stop script of the base image (#614) 
- ♻️ Use the same NGINX setup as the other apps (#613) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#612)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#611)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- 🔧 Update the NGINX configuration (#610) 
- 📚 Update our standard files (#609)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#608) 
- ⬆️ Move to version 6 of our workflows (#607) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#606)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#605)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#603)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for base image v22 (Alpine 3.25)

npm 12 refuses git dependencies by default, allow the one Grocy lists itself.

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update grocy/grocy to v4.8.1 (#604)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nodejs to v24.24.0-r0 (#602)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 (#601)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 (#600)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#599)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#598) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#597)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#596)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#595)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update PHP to v8.5.13-r0 (#594)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.7-r0 (#593)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nodejs to v24.22.3-r0 (#592) 
- ⬆️ Update alpine_3_24/git to v2.54.1-r0 (#591)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#590)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/patch to v2.8.1-r0 (#589) 
- ⬆️ Update alpine_3_24/nodejs to v24.22.1-r1 (#588) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.10 (#587)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
