# Changelog since v0.1.0
- 👷 Check and format everything with prek (#27) 
- ♻️ Use the shared stop script of the base image (#26) 
- ♻️ Use the same NGINX setup as the other apps (#25) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.7.0 (#24)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ✨ Use a renewed SSL certificate without a restart (#23)

* ✨ Use a renewed SSL certificate without a restart

* 🐛 Try a renewed certificate again if it fails at first 
- ✨ Check logins over the socket of the Supervisor (#22) 
- 🔧 Update the NGINX configuration (#21) 
- 📚 Update our standard files (#20)

Nothing changes in what we publish, so merging this does not have to publish it again: [skip ci] 
- 🔒 Lock the actions our workflows use (#19) 
- ⬆️ Move to version 6 of our workflows (#18) 
- 🔥 Remove tools Stirling PDF no longer uses (#17)

Stirling PDF 3.6 converts office documents, HTML and e-books by itself, so LibreOffice, unoserver, WeasyPrint, FontForge, ImageMagick and OpenCV are no longer called by anything. The symbol font LibreOffice brought along is still used, and is now installed by itself. 
- ⬆️ Update Stirling-Tools/Stirling-PDF to v3.6.3 (#8)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- 🚑 Fix slow office conversions by running unoserver (#16) 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.6.0 (#11)

* ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.6.0

* ⬆️ Update Debian packages for base image v9.6.0

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev> 
- ⬆️ Update imagemagick to v8:7.1.1.43+dfsg1-1+deb13u14 (#13)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update LibreOffice to v4:25.2.3-2+deb13u9 (#14)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update openjdk-25-jre-headless to v25.0.5+8-1~deb13u1 (#15)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.1 (#10)

Co-authored-by: frenck <195327+frenck@users.noreply.github.com>
Co-authored-by: copilot-swe-agent[bot] <198982749+Copilot@users.noreply.github.com> 
- ⬆️ Update hassio-addons/workflows action to v5 (#9) 
- ⬆️ Update Stirling-Tools/Stirling-PDF to v3.0.2 (#7)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update ghcr.io/hassio-addons/debian-base Docker tag to v9.5.0 (#6) 
- ⬆️ Update Stirling-Tools/Stirling-PDF to v3 (#5)

Co-authored-by: Franck Nijhof <frenck@frenck.nl> 
- ⬆️ Update weasyprint to v70 (#3) 
- ⬆️ Update imagemagick to v8:7.1.1.43+dfsg1-1+deb13u12 (#2) 
- Merge pull request #4 from hassio-addons/fix/nginx-deb13u8

Update nginx to 1.26.3-3+deb13u8 
- Update nginx to 1.26.3-3+deb13u8 
