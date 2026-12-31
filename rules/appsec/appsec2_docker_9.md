# Dockerfile YUM package manager is configured to skip GPG signature checks misconfiguration detected
RuleID: APPSEC2_DOCKER_9
Sev: MEDIUM
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec2-docker-9

## Impact

Using the --nogpgcheck option with the YUM package manager (yum) in Dockerfiles introduces security risks. This flag instructs YUM to bypass GPG signature verification when installing packages. By skipping the GPG signature check, the container could be exposed to tampered or malicious packages. This bypass can result in the inclusion of compromised software or vulnerable versions in the container image, potentially undermining the container's security and the integrity of applications contained within.

## How to Fix

- RUN yum install -y --nogpgcheck somepackage + RUN yum install -y somepackage
