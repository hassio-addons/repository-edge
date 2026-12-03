# Changelog since v0.30.7
- Clean up S6 service dependency graph (#800) 
- Make force noise 443 option configurable (#803)

* Make force noise 443 option configurable

* update force noise docs 
- Rename always_use_derp option to tweaks.always_use_derp - ***config is automatically updated*** (#802)

* Rename always_use_derp option to tweaks.always_use_derp - ***config is automatically updated***

* make warning, error, fatal logging and exit.nok usage consistent

warning: maybe not an error, or at least not now
error: sg. went wrong, app will start, but user must act something
fatal/exit.nok: sg. went wrong, app can't start up properly 
- Refactor subnet protection log messages (#809)

* fine tune subnet protection log messages

* fix subnet log 
- ⬆️ Update tailscale/tailscale to v1.106.3 (#810)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#808)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update App base image to v21.1.1 (#807)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update App base image to v21.1.0 (#805)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#804)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update App base image to v21.0.12 (#799)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.7-r0 (#797)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
