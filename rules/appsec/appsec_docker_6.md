# LABEL maintainer is used instead of MAINTAINER (deprecated) misconfiguration detected in code

ID: appsec/appsec_docker_6
Severity: Low
Tags: cortex-cloud, appsec

The LABEL instruction is much more flexible and recommended to replace the MAINTAINER (deprecated) instruction in a Dockerfile.

## Response

FROM base - MAINTAINER bad
