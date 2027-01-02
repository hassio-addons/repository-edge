# Changelog since v22.2.2
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#2362)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 🔧 Keep overrides on their current major version (#2361) 
- ⬆️ Update uuid to v14 (#2359)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#2360) 
- ⬆️ Update protobufjs to v8 (#2358)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update axios to v1 (#2357)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Add a persistent context store for new installations (#2348)

* ✨ Add a persistent context store for new installations

* 📚 Explain how to add the persistent store to an existing contextStorage 
- 🔒 Install from a lock file and verify npm signatures (#2356)

* 🔒 Install from a lock file and verify npm signatures

* 🔒 Override vulnerable dependencies with patched versions 
- ⬆️ Update js-yaml to v5.7.0 (#2355)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ♻️ Use the shared stop script of the base image (#2354) 
- ♻️ Use the same NGINX setup as the other apps (#2353) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#2352)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#2351)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- ✨ Check logins over the socket of the Supervisor (#2349) 
- 🐛 Fix and update the NGINX configuration (#2347) 
- 📚 Update our standard files (#2346)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#2345) 
- ⬆️ Move to version 6 of our workflows (#2343) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#2342)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update node-red-node-email to v6 (#2341)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update node-red-node-email to v5.5.5 (#2340)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update node-red-node-serialport to v2.2.0 (#2339)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update node-red to v5.0.12 (#2313)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update node-red-node-feedparser to v1.0.8 (#2323)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update node-red-node-suncalc to v1.3.0 (#2334)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#2338)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#2333)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for base image v22 (Alpine 3.25)

npm 12 removed --unsafe-perm, errors on unknown flags, refuses remote and git dependencies, and skips install scripts unless approved. Adjust the build for that, and keep user configured npm_packages installing as before.

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update node-red-contrib-home-assistant-websocket to v0.89.1 (#2325)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update node-red-node-email to v5.5.4 (#2331)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update node-red-node-smooth to v0.1.3 (#2332)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update node-red-node-serialport to v2.1.1 (#2324)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update js-yaml to v5.6.2 (#2335)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update js-yaml to v5.6.1 (#2327)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nodejs to v24.24.0-r0 (#2330)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 (#2329)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3-dev to v3.14.11-r0 (#2328)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 (#2326)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#2322)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#2321)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#2320)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#2318)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#2319)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/python3-dev to v3.14.10-r2 (#2317)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/py3-pip to v26.1.2-r1 (#2315)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.7-r0 (#2314)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nodejs to v24.22.3-r0 (#2312) 
- ⬆️ Update alpine_3_24/git to v2.54.1-r0 (#2311) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#2310) 
- ⬆️ Update node-red-contrib-home-assistant-websocket to v0.83.0 (#2309) 
- ⬆️ Update alpine_3_24/openssh to v10.3_p1-r2 (#2308)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/patch to v2.8.1-r0 (#2307) 
