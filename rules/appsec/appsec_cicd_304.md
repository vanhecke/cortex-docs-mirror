# NPM project contains unused dependencies in an Azure Repos repository
RuleID: APPSEC_CICD_304
Sev: LOW
Cat: Dependency Chains
Tags: cortex-cloud; appsec
src: ci-cd-security/dependency-chains/appsec-cicd-304

## Impact

NPM dependencies can potentially execute code during installation. Each added dependency expands the attack surface. Unused dependencies elevate the risk, as they unnecessarily widen the attack surface of a project without valid justification. An unused and compromised dependency exposes the project to unnecessary risks, potentially allowing malicious code to run on developers' endpoints, during build, or in production.
