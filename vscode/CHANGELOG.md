# Changelog since v7.2.0
- Give chats their MCP servers and skills over plain HTTP (#1198) 
- ⬆️ Update frenck/spook to v6.2.1 (#1197) 
- ⬆️ Update mariadb-client to v1:11.8.10+ds-0+deb13u1 (#1196) 
- ⬆️ Update esphome to v2026.12.3 (#1195)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Trust the workspace, and clean up closed sessions sooner (#1194)

Spook does not connect or recognize files in a folder that is not trusted,
and VS Code only shows a banner about that. The app is made to edit your own
configuration, so Workspace Trust is now off.

Every time Studio is opened, it starts a new extension host. Those of closed
sessions stayed for 3 hours and piled up in memory. They now go after 10
minutes.

The YAML extension also learns the !input tag. It sometimes checked a
blueprint before Spook took over, and its errors about the tag stayed.

This also updates openssl and locales to their security updates. 
- ⬆️: migrate config .github/renovate.json (#1193)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Give the changed files of code-server a new address (#1192)

Browsers keep the files of code-server for a year, and their address only
changes with its version. Studio already had this version before #1191, so
the pages of extensions stayed empty for people who had opened it before.

The address now carries a mark that is made from the changed files. A file
with a version in its address, like a.png?v=2, now also loads over HTTP. 
- Show the pages of extensions over plain HTTP (#1191)

VS Code loads such a page through a service worker, which a browser only
has over HTTPS. On http://homeassistant.local:8123 the page stayed empty,
like the preview of a Markdown file and most pages of Spook.

Over plain HTTP, code-server now shows them without a service worker and
gets their files straight from the server. Over HTTPS nothing changes. 
- Build in Spook, and remove what it replaces (#1187)

* Build in Spook, and remove what it replaces

* Use Spook 6.2.0

Spook for VS Code is in the Visual Studio Marketplace now, so its
version replaces the placeholder. 
- ⬆️ Update cdr/code-server to v4.151.0 (#1188)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update esphome to v2026.12.2 (#1189)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update home-assistant/cli to v6.2.0 (#1190)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.6.0 (#1185)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update esphome to v2026.11.1 (#1184)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update mariadb-client to v1:11.8.9+ds-0+deb13u1 (#1181)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update zsh to v5.9-8+b25 (#1183)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update openssl to v3.5.9-1~deb13u1 (#1182)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update locales to v2.41-12+deb13u5 (#1180)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update cdr/code-server to v4.146.0 (#1179)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update esphome to v2026.11.0 (#1177)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update home-assistant/cli to v6 (#1176)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update emilast/vscode-logfile-highlighter to v3.9.0 (#1175)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update home-assistant/cli to v5.7.0 (#1174)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update cdr/code-server to v4.145.2 (#1172)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.2 (#1170) 
- ⬆️ Update cdr/code-server to v4.145.0 (#1171) 
- ⬆️ Update emilast/vscode-logfile-highlighter to v3.8.0 (#1166)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update esphome to v2026.10.2 (#1169)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update cdr/code-server to v4.144.0 (#1168)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update esphome to v2026.10.1 (#1167)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update cdr/code-server to v4.143.1 (#1165) 
- 🔒 Explicitly request NET_RAW capability (#1161)

Co-authored-by: Claude Fable 5.1 <noreply@anthropic.com> 
- ⬆️ Update emilast/vscode-logfile-highlighter to v3.7.0 (#1160) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.1 (#1163)

Co-authored-by: frenck <195327+frenck@users.noreply.github.com>
Co-authored-by: copilot-swe-agent[bot] <198982749+Copilot@users.noreply.github.com> 
- ⬆️ Update hassio-addons/workflows action to v5 (#1164) 
- ⬆️ Update esphome to v2026.10.0 (#1162)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update home-assistant/cli to v5.6.0 (#1159)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update redhat-developer/vscode-yaml to v2 (#1158) 
- ⬆️ Update redhat-developer/vscode-yaml to v1.25.0 (#1156) 
- ⬆️ Update cdr/code-server to v4.141.0 (#1155)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update esphome to v2026.9.1 (#1153) 
- ⬆️ Update cdr/code-server to v4.140.0 (#1154) 
