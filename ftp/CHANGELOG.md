# Changelog since v7.0.0
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22 (#286)

* ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v22

* ⬆️ Update Alpine package pins for base image v22 (Alpine 3.25)

The base image moved to Alpine 3.25, so the pinned build dependencies
no longer existed. Also switch the libpam-pwdfile source tarball to the
Debian archive (with checksum verification), as the upstream GitHub
repository is gone, and point Renovate's Alpine datasource at v3.25.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev>
Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com> 
- ⬆️ Update alpine_3_24/openssl to v3.5.10-r0 (#285)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/openssl to v3.5.9-r2 (#284)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/openssl to v3.5.9-r1 (#283)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.10 (#281)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update hassio-addons/workflows action to v5 (#280) 
- ⬆️ Update ghcr.io/hassio-addons/base Docker tag to v21.0.9 (#277) 
- ⬆️ Update alpine_3_24/musl-dev to v1.2.6-r3 (#279) 
- ⬆️ Update base image to 21.0.8 and openssl to 3.5.9-r0 (#278) 
