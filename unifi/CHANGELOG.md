# Changelog since v5.3.2
- 🐛 Give UniFi more time to stop (#687)

The app had no `timeout`, so the Supervisor killed it 10 seconds after asking it
to stop. On one core and with an almost empty database, stopping already took up
to 9.5 seconds. Slower or busy machines need more than that, for example during
the cold backup of Home Assistant.

It's a maximum: the app still stops as soon as it's done. 
- ♻️ Use the shared stop script of the base image (#686) 
- 📚 Update our standard files (#685)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#684)

* 🔒 Lock the actions our workflows use

Nothing changes in the app itself, so merging this does not have to publish it again: [skip ci]

* Run the checks of the pull request 
- ⬆️ Move to version 6 of our workflows (#682) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#681)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update UniFi Network Application to v10.6.111 (#680)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
