# Changelog since v6.1.0
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#247)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#246) 
- Allow pools and servers (#215)

Chrony allows both pools and servers to be used simultaneously.
For example using a local time server in addition to a public
NTP service.
* Support both `ntp_pool` and `ntp_server` to be used at the same time.
* Add `maxsources` option to pool configuration.

Signed-off-by: SuperQ <superq@gmail.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ♻️ Use the shared stop script of the base image (#245) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#244)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 📚 Update our standard files (#243)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#242)

* 🔒 Lock the actions our workflows use

Nothing changes in the app itself, so merging this does not have to publish it again: [skip ci]

* Run the checks of the pull request 
- ⬆️ Move to version 6 of our workflows (#241) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#240)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#239)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#238)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for base image v22 (Alpine 3.25)

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#236)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#235)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#234)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#233)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.10 (#231)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update hassio-addons/workflows action to v5 (#230) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.9 (#229) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.8 (#228) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.7 (#227) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.6 (#226) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.5 (#225) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.4 (#224) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.3 (#223) 
