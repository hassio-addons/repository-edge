# Changelog since v6.0.1
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.7.1 (#442)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#441) 
- ✅ Test that the app works (#440) 
- 🐛 Make remote backup and restore work, when enabled (#439)

The app publishes port 8088 for `influxd backup` and `influxd restore`, but
InfluxDB only listened on 127.0.0.1 inside the app. So the port never worked
from another machine.

The service behind it has no login, and the port is published by default. So
this adds the `remote_backup` option, and InfluxDB only listens for others if
that is on and the port is set. Nothing changes for who doesn't turn it on. 
- ♻️ Use the shared stop script of the base image (#438) 
- ♻️ Use the same NGINX setup as the other apps (#437) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.7.0 (#436)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#435)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- ✨ Check logins over the socket of the Supervisor (#434) 
- 🔧 Update the NGINX configuration (#433) 
- 📚 Update our standard files (#432)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#431) 
- ⬆️ Move to version 6 of our workflows (#430) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#429)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update influxdata/chronograf to v1.11.9 (#427)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.6.0 (#428)

* ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.6.0

* ⬆️ Update Debian packages for base image v9.6.0

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
