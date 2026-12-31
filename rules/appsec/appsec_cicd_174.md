# NPM package lock file verifies integrity with weak hash algorithm
RuleID: APPSEC_CICD_174
Sev: LOW
Cat: Dependency Chains
Tags: cortex-cloud; appsec
src: ci-cd-security/dependency-chains/appsec-cicd-174

## Impact

Old versions of package-lock.json files using SHA-1 to verify the integrity of downloaded dependencies are vulnerable to collision attacks in which two inputs can produce the same output, meaning that attackers can create a malicious package with the same hash of a legitimate package, bypassing the integrity validation. An attacker who has gained access to a maintainer account could trick a pipeline that uses "npm ci" to securely install a package and verify the dependencies integrity by replacing a legitimate package with a malicious version that has the same hash, thereby introducing malicious code which could potentially reach production. Note: Due to SHA-1 vulnerabilities, it was deprecated by NIST in 2011.

## Recommended Solution - Buildtime

Update the SHA-1 hash to SHA-512 in the package-lock.json file: Open the local repository. Ensure npm CLI is updated to the latest version: run npm install -g npm@latest. Delete the node_modules folder (if it exists). Delete the package-lock.json file. Run npm i.
