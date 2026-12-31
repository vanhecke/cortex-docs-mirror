# Docker WORKDIR values are not absolute paths misconfiguration detected in code
RuleID: APPSEC_DOCKER_10
Sev: LOW
Cat: Compute
Subcat: Startup Script Leaks
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-docker-10

## Impact

This rule detects whether all WORKDIR values specified in Dockerfiles are absolute paths. Absolute paths prevent ambiguity, ensure correct directory navigate to the intended directory structure, and contribute to predictable behavior during image build and runtime. Therefore, we recommend always using absolute paths for WORKDIR instruction in Dockerfiles.

## How to Fix

To mitigate this issue, ensure that all WORKDIR instructions in your Dockerfile use absolute paths. Example: - WORKDIR relative/path + WORKDIR /absolute/path
