# Unencrypted channel used to download dependencies from NPM registry
RuleID: APPSEC_CICD_159
Sev: MEDIUM
Cat: Dependency Chains
Tags: cortex-cloud; appsec
src: ci-cd-security/dependency-chains/appsec-cicd-159

## Impact

Downloading packages using HTTP instead of HTTPS can make them vulnerable to man-in-the-middle attacks, which could potentially allow malicious code to be injected into the packages and executed on the CI or developer's endpoints. This could also expose internal packages to tampering. The dependency's download URL can be found in the package-lock.json file.

## Recommended Solution - Buildtime

Check the .npmrc file, and if it contains configurations for downloading a package using HTTP, modify it to use HTTPS. To update the dependency URL, uninstall the existing package using the npm uninstall <package> command, and then re-install the updated package using npm install over an encrypted channel.
