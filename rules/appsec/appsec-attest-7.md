# Unsigned image detected in registry
RuleID: APPSEC-ATTEST-7
Sev: MEDIUM
Cat: Artifact Integrity Validation
Subcat: Missing Attestation Enforcement
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-attest-7

## Impact

An existing image in the customer's registry has no signature attached. Covers legacy images and images that bypassed the CI/CD signing pipeline.
