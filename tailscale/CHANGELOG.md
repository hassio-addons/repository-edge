# Changelog since v0.32.2
- Temporary workaround for missing owner filter for tailscaled on ingress DNS proxy's inward OUTPUT chain, until HA OS 19.0 is released (#839)

* Temporary workaround for owner filter for tailscaled on ingress DNS proxy's OUTPUT chain (inward), until HA OS 19.0 is available

* fix shellchecks 
- Fix indentation in stage2_hook script (#840) 
- Use awk for log filtering instead of sed (#838)

BusyBox sed reads one line ahead so it knows whether the current line is the last one (the $ address). Line N is only processed once line N+1 arrives or the input closes.

stdbuf can't fix that, because this isn't a buffering problem: sed is deliberately holding the line. 
- Drop superfluous arguments from awk commands (#837) 
- Make regexs consistent in config.yaml (#836) 
- Make sed, grep and awk parameter usage consistent (#835) 
- Specify HA OS 19.0 as requirement in owner filter related error messages (#834) 
- Drop owner filter for tailscaled from ingress DNS proxy's OUTPUT chain (outward) (#833)

tailscaled has never used this 5553 port 
