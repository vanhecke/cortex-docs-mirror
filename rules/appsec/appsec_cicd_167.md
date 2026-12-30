# Unencrypted channel used in BitBucket repository to download dependencies from NPM registry

ID: appsec/appsec_cicd_167
Severity: Medium
Tags: cortex-cloud, appsec

Downloading packages using HTTP instead of HTTPS can make them vulnerable to man-in-the-middle attacks, which could potentially allow malicious code to be injected into the packages and executed on the CI or developer's endpoints. This could also expose internal packages to tampering. The dependency's download URL can be found in the package-lock.json file.
