# Copy is not used instead of Add in Dockerfiles misconfiguration detected in code

ID: appsec/appsec_docker_4
Severity: Low
Tags: cortex-cloud, appsec

The Copy instruction simply copies files from the local host machine to the container file system. The Add instruction could potentially retrieve files from remote URLs and perform operations such as unpacking them. The Add instruction, therefore, introduces security risks. For example, malicious files may be directly accessed from URLs without scanning, or there may be vulnerabilities associated with decompressing them We recommend you use the Copy instruction instead of the Add instruction in the Dockerfile.

## Response

- ADD config.txt /app/
