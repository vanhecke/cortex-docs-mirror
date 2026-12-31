# A user for the container has not been created misconfiguration detected in code
RuleID: APPSEC_DOCKER_3
Sev: LOW
Cat: Compute
Subcat: Default Credentials Or Auth
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-docker-3

## Impact

The rule's primary purpose is to verify that a dedicated user has been explicitly created for running the container. This is essential to avoid running the container with root privileges, which could introduce significant security risks in case of a compromise. Running containers as a non-root user reduces the potential impact of a security breach.

## How to Fix

FROM base + RUN useradd -m appuser + USER appuser
