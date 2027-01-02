# Changelog since v5.3.2
- 👷 Check and format everything with prek (#689) 
- 🐛 Let the UniFi database stop cleanly (#688)

UniFi starts its own MongoDB database, but leaves it running when it stops. S6
then asked the database to stop as the very last thing, and killed it 3 seconds
later. With a lot of collections on a slow machine that is not enough: the
database was killed while it was still writing, and had to recover on the next
start.

The app now stops the database itself once UniFi has ended, and waits for it up
to 90 seconds. That leaves UniFi some of the 120 seconds the Supervisor gives us. 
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
