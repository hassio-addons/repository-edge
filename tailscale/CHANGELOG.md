# Changelog since v0.31.1
- ⬆️ Update alpine_3_24/nginx to v1.30.9-r0 (#817)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- ⬆️ Update alpine_3_24/nginx to v1.30.8-r2 (#816)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Handle IPv6-only tailnets (#801)

* handle ipv6 only tailnets

* properly support ipv6 hassio network

redirect all packets from hassio aiming MagicDNS, not only coming from hassio dns and su

* forwarding variable names

* ipv6

* update IPv6 related docs 
- allow DNS query forwarding toward exit nodes (#811) 
