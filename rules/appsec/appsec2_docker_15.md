# Dockerfile sets YUM configuration to disable SSL verification misconfiguration detected in code

ID: appsec/appsec2_docker_15
Severity: High
Tags: cortex-cloud, appsec

Using the command yum-config-manager --save --setopt=sslverify=false in Dockerfiles is insecure. This command configures YUM (Yellowdog Updater Modified) to bypass SSL certificate verification when interacting with repositories. Disabling SSL verification for YUM can put the container and its underlying applications at risk of man-in-the-middle (MitM) attacks. In such scenarios, unauthorized individuals can intercept, modify, or listen in on the traffic between the YUM package manager and the repository servers. This can lead to the installation of malicious or compromised packages, introducing vulnerabilities into the Docker image.

## Response

- RUN yum-config-manager --save --setopt=sslverify=false + RUN yum-config-manager --save --setopt=sslverify=true
