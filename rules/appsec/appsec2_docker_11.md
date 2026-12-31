# Dockerfile APT package manager is configured to force package installations without prompts or verif
RuleID: APPSEC2_DOCKER_11
Sev: HIGH
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec2-docker-11

## Impact

Using the --force-yes option with the APT package manager (apt-get) in Dockerfiles is perilous. This flag forces APT to acknowledge all prompts and can potentially permit unauthenticated packages, which significantly jeopardizes the integrity of the installed software. When --force-yes is enabled, the automated acceptance of prompts can allow potentially malicious or compromised packages to be installed without any user intervention or verification. This can lead to the embedding of malicious software or insecure versions into your Docker images.

## How to Fix

- RUN apt-get update && apt-get install -y --force-yes somepackage + RUN apt-get update && apt-get install -y somepackage
