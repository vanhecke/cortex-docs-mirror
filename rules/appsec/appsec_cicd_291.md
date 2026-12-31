# Unencrypted channel used by '.npmrc' file of an Azure repository to download dependencies from proxy
RuleID: APPSEC_CICD_291
Sev: MEDIUM
Cat: Dependency Chains
Tags: cortex-cloud; appsec
src: ci-cd-security/dependency-chains/appsec-cicd-291

## Impact

Using HTTP instead of HTTPS to download packages through a proxy can make them vulnerable to man-in-the-middle attacks. These attacks could potentially inject malicious code into the packages, which may then be executed on the CI or developer's endpoints. This also poses a risk of exposing internal packages to tampering.
