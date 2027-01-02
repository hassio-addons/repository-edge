# Changelog since v1.0.0
- 📚 Say app instead of add-on (#119) 
- 👷 Check and format everything with prek (#118) 
- 🐛 Stop Folding@home at once while the client is starting (#117)

The service that tells the client to start folding waits up to 5 minutes until
the client answers. It was a oneshot, and S6 can't stop the app while it waits
for a oneshot. So stopping the app in that time, or a client that crashed while
starting, left the app hanging until it was killed.

It's a longrun now, which S6 can stop at any time. It still asks the client to
fold once per start of the app: the client remembers that when only its own
service starts again, and a pause by the user is left alone. 
- 🐛 Give Folding@home time to save its work when it stops (#116)

The app had no `timeout`, so the Supervisor killed it 10 seconds after asking it
to stop. That can be too short: the client waits for its folding cores to write
a checkpoint, and only gives up on a core after 60 seconds. Upstream allows 60
seconds in its systemd service for the same reason.

90 seconds also leaves room for what the client does before and after that. It's
a maximum: the app still stops as soon as the client is done. 
- ♻️ Use the shared stop script of the base image (#115) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.7.0 (#113) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.7.0 (#114)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 📚 Update our standard files (#112)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#111) 
- ⬆️ Move to version 6 of our workflows (#110) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#109)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.6.0 (#108)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update libexpat1 to v2.9.0-1~deb13u1 (#107)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.2 (#106) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.1 (#104) 
- ⬆️ Update hassio-addons/workflows action to v5 (#105) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.0 (#103) 
