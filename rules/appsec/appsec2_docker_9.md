# Dockerfile YUM package manager is configured to skip GPG signature checks misconfiguration detected

ID: appsec/appsec2_docker_9
Severity: Medium
Tags: cortex-cloud, appsec

Using the --nogpgcheck option with the YUM package manager (yum) in Dockerfiles introduces security risks. This flag instructs YUM to bypass GPG signature verification when installing packages. By skipping the GPG signature check, the container could be exposed to tampered or malicious packages. This bypass can result in the inclusion of compromised software or vulnerable versions in the container image, potentially undermining the container's security and the integrity of applications contained within.

## Response

- RUN yum install -y --nogpgcheck somepackage + RUN yum install -y somepackage
