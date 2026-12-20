# Changelog since v0.32.1
- Fix link-local filter for subnet protection (#831) 
- Skip link-local addresses when setting up forwarding (#829)

* Skip link-local addresses when setting up forwarding

* simplify ipv6 regex, use string comparison for ipv4

---------

Co-authored-by: Laszlo Magyar <lmagyar1973@gmail.com> 
- ⬆️ Update App base image to v22 (#828)

* ⬆️ Update App base image to v22

* bump Alpine to 3.25 in renovate.json

* Update alpine_3_25/bind-tools to v9.20.30-r1

* Update alpine_3_25/busctl to v255.24-r2

* Update alpine_3_25/coreutils to v9.11-r3

* Update alpine_3_25/socat to v1.8.1.3-r1

* Update alpine_3_25/iproute2 to v7.3.0-r0

* Update alpine_3_25/dnsmasq to v2.93-r0

* Update alpine_3_25/ipcalc to v1.2.0-r0

* Update alpine_3_25/ethtool to v7.2-r0

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Laszlo Magyar <lmagyar1973@gmail.com> 
