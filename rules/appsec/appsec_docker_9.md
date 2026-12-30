# Docker APT is used misconfiguration detected in code

ID: appsec/appsec_docker_9
Severity: Low
Tags: cortex-cloud, appsec

This rule detects whether the apt (Advanced Package Tool) command is used within Dockerfile RUN instructions. We recommend that you do not run the apt`` command within Dockerfiles, due to potential instability and security vulnerabilities.

## Response

Replace apt with apt-get`` for package management within Dockerfile RUN commands. In the example below, apt is replaced with apt-get to ensures a more reliable and secure package installation process.
