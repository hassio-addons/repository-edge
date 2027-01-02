# Changelog since v7.10.0
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#993)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#992) 
- 🐛 Stop quickly when no Z-Wave stick is set up (#991)

The discovery service waits until the Z-Wave server answers, which doesn't happen without a stick. It was a oneshot, and S6 can't stop the app while it waits for one. So the app only stopped when the Supervisor killed it after 30 seconds.

It's a longrun now, which S6 can stop at any time. Once the server answers, Home Assistant still gets the discovery. 
- 🔒 Install from a lock file and verify npm signatures (#990) 
- ♻️ Use the shared stop script of the base image (#989) 
- ♻️ Use the same NGINX setup as the other apps (#988) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#987)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 🐛 Fix and update the NGINX configuration (#986) 
- 📚 Update our standard files (#985)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#984)

* 🔒 Lock the actions our workflows use

Nothing changes in the app itself, so merging this does not have to publish it again: [skip ci]

* Run the checks of the pull request 
- ⬆️ Move to version 6 of our workflows (#982) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#981)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#980)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#977)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for base image v22 (Alpine 3.25)

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update zwave-js/zwave-js-ui to v11.29.0 (#979)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update zwave-js/zwave-js-ui to v11.28.1 (#978)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
