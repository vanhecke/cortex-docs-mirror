# Unencrypted channel used by '.npmrc' file of an Azure repository to download dependencies from regis

ID: appsec/appsec_cicd_292
Severity: Medium
Tags: cortex-cloud, appsec

Using HTTP instead of HTTPS to download packages from a registry can make them vulnerable to man-in-the-middle attacks. These attacks could potentially inject malicious code into the packages, which may then be executed on the CI or developer's endpoints. This also poses a risk of exposing internal packages to tampering.
