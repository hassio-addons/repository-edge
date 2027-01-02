# Changelog since v0.34.1
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.1 (#562)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 👷 Check and format everything with prek (#561) 
- ♻️ Use the shared stop script of the base image (#560) 
- ♻️ Use the same NGINX setup as the other apps (#559) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.1.0 (#558)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#557)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- 🐛 Fix and update the NGINX configuration (#556) 
- 🔒 Only serve the files TasmoAdmin's pages and devices need (#555) 
- 📚 Update our standard files (#554)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#553) 
- ⬆️ Move to version 6 of our workflows (#551) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#550)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- DOCS.md: Minor edits (#534)

* Fix paste typo
* Consistently use the same quotes

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22.0.1 (#549)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update TasmoAdmin/TasmoAdmin to v5.1.3 (#548)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#547)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine packages for base image v22 (Alpine 3.25)

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- 🐛 Fix direct access to sensitive files under /data (#539)

The regex location for static assets took precedence over the prefix
location denying /data/, so any .json file in the data volume (notably
MyConfig.json, containing the admin password hash and MQTT credentials)
was served unauthenticated. Using ^~ skips regex evaluation for /data/
entirely. Firmware downloads are unaffected since /data/firmwares is
the longer prefix.

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- 🐛 Add php85-openssl extension (#544)

TasmoAdmin v5 uses openssl for device password encryption
(DevicePasswordCipher). The PHP openssl extension is not loaded in
the image, causing a fatal error and HTTP 500 on every request:

    PHP Fatal error: Uncaught Error: Call to undefined function
    TasmoAdmin\openssl_cipher_iv_length() in
    src/DevicePasswordCipher.php:19

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 (#546)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 (#545)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.1 (#543)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r1 (#542)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update TasmoAdmin/TasmoAdmin to v5.1.2 (#541)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.1.0 (#540)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r0 (#538)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.12 (#537)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update PHP to v8.5.13-r0 (#536)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.7-r0 (#535)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.11 (#533) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.10 (#532)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
