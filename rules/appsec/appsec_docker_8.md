# Last USER is root misconfiguration detected in code

ID: appsec/appsec_docker_8
Severity: Low
Tags: cortex-cloud, appsec

The Docker containers by default run with the root privilege and so does the application that runs inside the container. This is a major concern from the security perspective because hackers can gain root access to the Docker host by hacking the application running inside the container.

## Response

Remove USER root or add a non-root user after. [,Dockerfile] FROM base - USER root
