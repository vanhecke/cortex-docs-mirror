# Unsigned artifact push to registry detected in pipeline
RuleID: APPSEC-ATTEST-5
Sev: HIGH
Cat: Artifact Integrity Validation
Subcat: Missing Attestation Enforcement
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-attest-5

## Impact

A new artifact was pushed to a configured registry without any cosign signature attached. Maps to OWASP CICD-SEC-09 (Improper Artifact Integrity Validation).
