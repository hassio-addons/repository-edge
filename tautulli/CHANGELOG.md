# Changelog since v6.1.2
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.7.1 (#476)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Add Ingress and sidebar support (#445)

* Create config.yaml

* Create ingress.conf

* Update config.yaml

* Rename ingress.conf to tautulli/ingress.conf

* Delete config.yaml

* Update config.yaml

* Fix/sidebar ingress (#1)

* Fix Tautulli sidebar ingress

* Keep ingress redirects on Home Assistant origin

* Add ingress-only authentication option

* Gate direct access on Tautulli authentication

* Secure direct access with addon credentials

* Remove authentication from first-run wizard

* Update Tautulli logo

* Update Tautulli to 2.17.2

* Modernize addon metadata

* Prepare Tautulli addon 0.3.0

* Add community health documentation

* Refresh add-on documentation

* Revert "Refresh add-on documentation"

This reverts commit 80537edf9f420342c77af9f1ac973e3757990be9.

* Revert "Add community health documentation"

This reverts commit 625c2f1d4a50f9307f6cc16c0985f830ea0ab535.

* Address ingress proxy review feedback

* Allow Home Assistant integration access to the Tautulli API (#2)

* Allow Home Assistant to access Tautulli API

* Document Home Assistant Tautulli integration setup

* Address upstream ingress review feedback

* Remove ingress tokens from proxy logs

---------

Co-authored-by: Franck Nijhof <git@frenck.dev> 
- 🎨 Use four spaces in the Dockerfile (#475) 
- 👷 Check and format everything with prek (#474) 
- ♻️ Use the shared stop script of the base image (#473) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.7.0 (#472)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 📚 Update our standard files (#471)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#470) 
- ⬆️ Move to version 6 of our workflows (#468) 
- ⬆️ Update hassio-addons/workflows action to v5.0.1 (#467)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update Tautulli/Tautulli to v2.19.2 (#466)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update Tautulli/Tautulli to v2.19.1 (#464)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.6.0 (#465)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.2 (#463) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.1 (#461) 
- ⬆️ Update hassio-addons/workflows action to v5 (#462) 
