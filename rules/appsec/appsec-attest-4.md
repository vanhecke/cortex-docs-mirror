# Image signature verification failed due to invalid signature in pipeline
RuleID: APPSEC-ATTEST-4
Sev: CRITICAL
Cat: Artifact Integrity Validation
Subcat: Attestation Integrity Violation
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-attest-4

## Impact

The cortex-cli attest verify command run in the pipeline detected a tampered or cryptographically invalid signature on an artifact about to be deployed.
