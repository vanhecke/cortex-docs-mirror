# Missing integrity check for downloaded executable in GitHub Actions pipeline
RuleID: APPSEC_CICD_108
Sev: MEDIUM
Cat: Artifact Integrity Validation
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-cicd-108

## Impact

Executables are downloaded and executed during a pipeline run without being validated for integrity, a check which verifies the executable's content. An attacker who compromises the executable can execute code in the pipeline that can exfiltrate credentials or affect the build process in order to ship malicious code or artifacts to production.
