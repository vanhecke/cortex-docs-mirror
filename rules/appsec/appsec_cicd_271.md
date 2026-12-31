# Unencrypted channel used by '.npmrc' file of a GitHub repository to download dependencies from regis
RuleID: APPSEC_CICD_271
Sev: MEDIUM
Cat: Dependency Chains
Tags: cortex-cloud; appsec
src: ci-cd-security/dependency-chains/appsec-cicd-271

## Impact

Using HTTP instead of HTTPS to download packages from a registry can make them vulnerable to man-in-the-middle attacks. These attacks could potentially inject malicious code into the packages, which may then be executed on the CI or developer's endpoints. This also poses a risk of exposing internal packages to tampering.
