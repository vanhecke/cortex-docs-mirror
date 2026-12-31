# Copy is not used instead of Add in Dockerfiles misconfiguration detected in code
RuleID: APPSEC_DOCKER_4
Sev: LOW
Cat: Compute
Subcat: Startup Script Leaks
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec-docker-4

## Impact

The Copy instruction simply copies files from the local host machine to the container file system. The Add instruction could potentially retrieve files from remote URLs and perform operations such as unpacking them. The Add instruction, therefore, introduces security risks. For example, malicious files may be directly accessed from URLs without scanning, or there may be vulnerabilities associated with decompressing them We recommend you use the Copy instruction instead of the Add instruction in the Dockerfile.

## How to Fix

- ADD config.txt /app/
