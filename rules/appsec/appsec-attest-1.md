# Artifact signing operation failure detected in pipeline
RuleID: APPSEC-ATTEST-1
Sev: CRITICAL
Cat: Artifact Integrity Validation
Subcat: Attestation Lifecycle Failure
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-attest-1

## Impact

The cortex-cli attest sign command failed during a CI/CD pipeline run (e.g. key unavailable, token rejected, registry push permission denied). The build artifact was NOT signed.
