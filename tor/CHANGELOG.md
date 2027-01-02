# Changelog since v8.2.0
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#383)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✅ Test what the app does with its options (#382) 
- 🐛 Remove the access of clients that are not in the options anymore (#381) 
- 🐛 Fix ports with an IP address and without a published port (#380) 
- 👷 Check and format everything with prek (#379) 
- ✅ Test that the app works (#378) 
- 📚 Explain the ports of the SOCKS and HTTP proxy (#377)

Ports 9050 and 9080 are published by default, while the proxies behind them are
off by default. Turning the ports off by default would break the proxy of
everybody who only turned on the option, so tell what they are for instead.

Also mention that the HTTP proxy has no login, as we already did for SOCKS. 
- ♻️ Use the shared stop script of the base image (#376) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#363)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 📚 Update our standard files (#375)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#374)

* 🔒 Lock the actions our workflows use

Nothing changes in the app itself, so merging this does not have to publish it again: [skip ci]

* Run the checks of the pull request 
- ⬆️ Move to version 6 of our workflows (#372) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#371)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- docs: update Tor docs link (#349)

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#368)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for base image v22 (Alpine 3.25)

Uses base image 22.0.1, which is needed to install the build dependencies: Alpine 3.25 moved to a newer musl than the one in 22.0.0.

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update alpine_3_24/tor to v0.4.9.18-r0 (#366)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️: migrate config .github/renovate.json (#365)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/openssl to v3.5.10-r0 (#364)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/openssl to v3.5.9-r2 (#362)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#361)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#360)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/tor to v0.4.9.17-r0 (#358)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/openssl to v3.5.9-r1 (#359)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/go to v1.26.11-r0 (#357)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/git to v2.54.1-r0 (#356) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#355)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/tor to v0.4.9.15-r0 (#354) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.10 (#353)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/go to v1.26.10-r0 (#352)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
