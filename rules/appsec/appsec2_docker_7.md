# Dockerfile APK package manager is configured to allow untrusted repositories misconfiguration detect

ID: appsec/appsec2_docker_7
Severity: Medium
Tags: cortex-cloud, appsec

Using the --allow-untrusted option with the APK package manager (apk) in Dockerfiles is a significant security risk. This flag tells APK to skip the signature verification process for packages, allowing the installation of packages that have not been cryptographically signed. By bypassing the signature verification, you expose your Docker containers to potential threats like tampered packages, which can lead to the inclusion of malicious code or vulnerable software versions in your container images.

## Response

- RUN apk add --no-cache --allow-untrusted somepackage + RUN apk add --no-cache somepackage
