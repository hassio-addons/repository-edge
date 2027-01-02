# Changelog since v0.32.3
- Show timestamps in app logs by default (#821)

* Show timestamps in app logs by default

* Make sed, grep and awk parameter usage consistent

* Remove timestamp for web service also

* Drop superfluous arguments from awk commands

* Use awk for log filtering instead of sed

BusyBox sed reads one line ahead so it knows whether the current line is the last one (the $ address). Line N is only processed once line N+1 arrives or the input closes.

stdbuf can't fix that, because this isn't a buffering problem: sed is deliberately holding the line.

* make tailscaled to use log-formatter

---------

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#860)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#859) 
- 🐛 Stop quickly when Tailscale is not logged in (#858)

The post-tailscaled service waits for the login. It was a oneshot, and S6 can't stop the app while it waits for one. So without a login, the app only stopped when the Supervisor killed it after 120 seconds, without cleaning up its network rules.

It's a longrun now, which S6 can stop at any time. A dependency on it doesn't wait for the login anymore, so everything that needs a login moved from the user bundle to a new logged-in bundle. The post-tailscaled service starts that bundle after the login. If that fails, the app stops with exit code 1, as before. 
- ♻️ Use the shared stop script of the base image (#857) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#856)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ♻️ Use the same NGINX setup as the other apps (#855) 
- Mention confirming the HTTP server settings after restart (#853)

* Mention confirming the HTTP server settings after restart

* add Note prefix, remove link

---------

Co-authored-by: Laszlo Magyar <lmagyar1973@gmail.com> 
- 🐛 Fix and update the NGINX configuration (#852) 
- 📚 Update our standard files (#851)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#850) 
- Use a 5s startup healthcheck interval (#788)

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Move to version 6 of our workflows (#848) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#847)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update App base image to v22.0.1 (#846)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Refactor finish scripts (#845) 
- Common log-formatter service for magicdns-ingress-ipv4-proxies and web services (#842) 
- Fix some typos (#843)

* fix formatting

* Fix typos in docs

* fix typos in log messages

---------

Co-authored-by: Andrii Abramov <11317222+aaabramov@users.noreply.github.com> 
- Log warning when watchdog is disabled (#844) 
- Recommend enabling the Watchdog option in docs (#841)

* Fix typos in docs

* Recommend enabling the Watchdog option in docs

* reword docs

* Revert "Fix typos in docs"

This reverts commit a8b605169ea010080487c18a408cd4fb252dd477.

* move paragraph

---------

Co-authored-by: Laszlo Magyar <lmagyar1973@gmail.com> 
