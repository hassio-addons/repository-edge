# Changelog since v0.31.1
- Display error banner after non-fatal startup errors (#825)

* display error banner service and calling script

* fine tune key expiry and dns config messages

* disable exit node instead of halting app startup

* split extra long log messages

* fix typos

* test IPv6 in services.target

* fix shellcheck

* fine tune services target log messages

* use ipcalc for IPv6 address validation

* fix failed merge conflict resolution

* better regex 
- Log only warning for missing xt-owner filter in case of ingress proxy (#824) 
- ⬆️ Update tailscale/tailscale to v1.106.5 (#823)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com> 
- Create IPv4->IPv6 MagicDNS proxy for IPv6-only tailnets (#822)

* add socat proxies for ipv6-only tailnets (no auto-reconfig yet)

* fix socat log

* properly check ipvx availability

* Fix IP address cache handling of MagicDNS ingress proxy

* disable shellcheck, the input for grep -q is way below the buffer size

* Add reuseaddr option to socat command

Updated socat command to include reuseaddr option for better handling of UDP connections.

Co-authored-by: Copilot Autofix powered by AI <175728472+Copilot@users.noreply.github.com>

---------

Co-authored-by: Copilot Autofix powered by AI <175728472+Copilot@users.noreply.github.com> 
- Reconfigure forwarding to host when host IP changes (#820)

* move SU accessibility test from subnet to dispatcher

* longrun forwarding service

* fix forwarding

* fix race in dispatcher

* fix forwarding, thanks bunny

* fix forwarding, again, thanks bunny

* fix forwarding

* simplify regexes

* remove workaround

* make warning, error, fatal logging and exit.nok usage consistent

warning: maybe not an error, or at least not now
error: sg. went wrong, app will start, but user must act something
fatal/exit.nok: sg. went wrong, app can't start up properly

* use pkill

* properly check ipvx availability

* check LAN availability on startup of subnet protection

* fix unnecessary default interface check in nm-dispatcher-monitor

* remove caching from subnet-routes

* increase robustness for forwarding config change tests

* fix forwarding config change reporting for IPv6-only tailnets 
- Make warning, error and fatal logging consistent (#819)

* make warning, error, fatal logging and exit.nok usage consistent

warning: maybe not an error, or at least not now
error: sg. went wrong, app will start, but user must act something
fatal/exit.nok: sg. went wrong, app can't start up properly

* refactor wait-for-local-network's error logging 
- Recalculate subnet protection on the reapply nm-dispatcher action also (#818) 
- Properly handle s6 service readiness notifications (#813)

* readiness - web, nginx

* readiness - magicdns

* readiness - nm-dispatcher, protect-subnets

* readiness - tailscaled

* readiness - share

* readiness - taildrop

* readiness - magicdns (fine tuning)

* readiness - nm-dispatcher, protect-subnets (fine tuning)

* readiness - tailscaled (fine tuning)

* fix magicdns readiness

Make it independent from outside conditions, like WAN access.

* readiness - magicdns (refactor)

* readiness - dispatcher, subnet (fix halt)

* readiness - fix protect subnets

* fix magicdns

* fix dispatcher

* fix readiness shellchecks

* fix readiness, thanks bunny

* fix readiness, again, thanks bunny

* fix readiness

* always run tailscaled with tailscaled gid

* make tailscaled exempt from OUPTPUT rules

* test xt-owner availability (workaround)

* on error abort proxy reconfigurator's pipeline also

* fix typos

* use pkill

* properly restart proxies

* use busybox cat

* comment on busybox's cat

* fix shellcheck

* fix pgrep

* fix tailscaled group creation

* fix adding root to tailscaled group 
- Allow remote backend targets for Tailscale Services (#796)

* fix: validate Tailscale service targets

* fix: preserve imported remote service targets

* test: exercise service import target preservation

* refactor: simplify service target validation and test with Bats

Validate services.target as scheme://host:port with a single, readable
regular expression. Tailscale itself validates the host (net.ParseIP /
dnsname.ValidHostname in ipn.ExpandProxyTargetValue), so only the syntax,
bracketed IPv6 and the port range are checked here.

Drop the hand-written IPv4 octet and "IPv4 shaped hostname" rules and the
long documentation paragraph that explained them.

Replace the Python tests, which copied part of the services run script
and re-implemented bashio in Python, with Bats tests that execute the real
run script and the real bashio and jq. Only the Supervisor API, /data and
the tailscale binary are stubbed. The jq programs that parse
`tailscale serve status --json` are covered with fixtures matching the
ipn.ServeConfig JSON.

Run the tests in the app's base image from a small workflow, as the shared
app CI does not run them.

* docs: reword services option description

Drop the awkward "address, furthermore a protocol" and make the
sentence describe both local and reachable services.

* refactor: drop committed tests and workflow, simplify docs

Remove the Bats tests, fixtures and the custom tests workflow: the repository
has no unit-test framework for this option and the shared app CI does not run
them. The patch is now only what the feature needs:

- services.target accepts an IPv4 address, a bracketed IPv6 address or a DNS
  hostname with a port, besides localhost; Tailscale validates the host.
- the first-start import no longer rewrites targets to 127.0.0.1.
- the option description in DOCS.md and en.yaml says so.

* fix: reject malformed DNS labels in service targets

Restrict the target host to valid DNS labels, as Tailscale does, so hosts such as -nas, nas- and nas..local are rejected by the schema.

* better regex

---------

Co-authored-by: Laszlo Magyar <lmagyar1973@gmail.com> 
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
