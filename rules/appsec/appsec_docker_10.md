# Docker WORKDIR values are not absolute paths misconfiguration detected in code

ID: appsec/appsec_docker_10
Severity: Low
Tags: cortex-cloud, appsec

This rule detects whether all WORKDIR values specified in Dockerfiles are absolute paths. Absolute paths prevent ambiguity, ensure correct directory navigate to the intended directory structure, and contribute to predictable behavior during image build and runtime. Therefore, we recommend always using absolute paths for WORKDIR instruction in Dockerfiles.

## Response

To mitigate this issue, ensure that all WORKDIR instructions in your Dockerfile use absolute paths. Example: - WORKDIR relative/path + WORKDIR /absolute/path
