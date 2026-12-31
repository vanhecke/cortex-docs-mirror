# Deprecated package used in NPM project
RuleID: APPSEC_CICD_268
Sev: HIGH
Cat: Dependency Chains
Tags: cortex-cloud; appsec
src: ci-cd-security/dependency-chains/appsec-cicd-268

## Impact

Deprecated packages can pose security risks to the project such as code vulnerabilities that can be discovered overtime and malicious package takeover due to configuration that change over time like the maintainer's email domain expiring.

## Recommended Solution - Buildtime

Remove the deprecated package from the project by executing ‘npm uninstall <PACKAGE_NAME>’.
