# LABEL maintainer is used instead of MAINTAINER (deprecated) misconfiguration detected in code
RuleID: APPSEC_DOCKER_6
Sev: LOW
Cat: Compute
Subcat: Unsanctioned Resource Or Type
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-docker-6

## Impact

The LABEL instruction is much more flexible and recommended to replace the MAINTAINER (deprecated) instruction in a Dockerfile.

## How to Fix

FROM base - MAINTAINER bad
