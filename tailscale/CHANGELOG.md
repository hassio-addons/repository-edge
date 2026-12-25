# Changelog since v0.32.2
- Drop superfluous arguments from awk commands (#837) 
- Make regexs consistent in config.yaml (#836) 
- Make sed, grep and awk parameter usage consistent (#835) 
- Specify HA OS 19.0 as requirement in owner filter related error messages (#834) 
- Drop owner filter for tailscaled from ingress DNS proxy's OUTPUT chain (outward) (#833)

tailscaled has never used this 5553 port 
