# Changelog since v24.2.1
- ✅ Test what the app does with its options (#1227)

* ✅ Test what the app does with its options

* Tell a shared session from a separate one 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#1228)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 🐛 Run commands over SSH when sessions are shared (#1226) 
- 🐛 Keep running after a connection with the debug log level (#1225) 
- 📚 Say app instead of add-on (#1224) 
- 👷 Check and format everything with prek (#1223) 
- Add support for auth via TrustedUserCAKeys (#1200)

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- Install custom packages once the network is up (#1199)

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- Rename addons/addon_configs to local_apps/app_configs, with backwards compatibility (#1158)

* Implement legacy paths for backwards compatibility

Added support for legacy paths for backwards compatibility, enabling existing installs to work as before unless explicitly disabled.

* Update legacy maps to local_apps/all_app_configs

* Add legacy_paths option to SSH config

Enabled unless explicitly turned off, so existing installs keep backwards compatibility.

* Document 'legacy_paths' option in app configuration

Added documentation for the 'legacy_paths' option in app configuration.

---------

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ♻️ Use the shared stop script of the base image (#1222) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#1221)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 📚 Update our standard files (#1219)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#1218) 
- ⬆️ Move to version 6 of our workflows (#1216) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#1215)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_25/tmux to v3.8b-r0 (#1214)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_25/sqlite to v3.54.1-r2 (#1213)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Remove executable bits from .zshrc (#1209)

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#1197)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update home-assistant/cli to v6.2.0 (#1198)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#1206)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* Update pinned Alpine packages for Alpine 3.25

The v22 base image moves to Alpine 3.25, which no longer carries several
of the pinned package versions. Bump all pins to their Alpine 3.25
versions and point the Renovate Alpine datasource at v3.25.

* ⬆️ Update alpine_3_25/screen to v5.0.4-r0

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update alpine_3_24/nano-syntax to v9.4-r0 (#1205)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nano to v9.4-r0 (#1204)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update Python to v3.14.11-r0 (#1203)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/libffi-dev to v3.8.3-r0 (#1202)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/sqlite to v3.54.1-r1 (#1201)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update OpenSSL to v3.5.10-r0 (#1196)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/libffi-dev to v3.8.2-r0 (#1195)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#1194)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/libxml2-utils to v2.13.9-r5 (#1192)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/screen to v5.0.3-r0 (#1191)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update home-assistant/cli to v6 (#1183)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update Python to v3.14.10-r2 (#1188)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/py3-pip to v26.1.2-r1 (#1187)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/libffi-dev to v3.8.1-r0 (#1189)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update OpenSSL to v3.5.9-r1 (#1184)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#1190)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/mariadb-client to v11.8.10-r0 (#1185)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/libxml2-utils to v2.13.9-r3 (#1186)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update home-assistant/cli to v5.7.0 (#1181)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update Docker to v29.9.3-r1 (#1179)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/git to v2.54.1-r0 (#1178)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#1177) 
- ⬆️ Update alpine_3_24/zlib-dev to v1.4-r0 (#1175)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/rsync to v3.5.2-r1 (#1174) 
- ⬆️ Update Docker to v29.9.3-r0 (#1173)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
