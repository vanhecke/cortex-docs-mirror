# Port 22 is exposed misconfiguration detected in code

ID: appsec/appsec_docker_1
Severity: Low
Tags: cortex-cloud, appsec

This rule detects whether port 22 is exposed in Dockerfiles. Exposing port 22 in Docker containers poses security risks by potentially allowing unauthorized users to gain SSH access. Therefore, avoid exposing port 22 and use more secure methods for managing and accessing your containers.

## Response

To mitigate this issue, remove any EXPOSE instructions related to port 22. Consider using more secure alternatives to SSH for managing your containers. Example: - EXPOSE 22 + # Do not expose port 22 ...
