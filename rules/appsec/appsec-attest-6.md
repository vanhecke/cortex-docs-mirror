# Invalid artifact signature detected in registry
RuleID: APPSEC-ATTEST-6
Sev: CRITICAL
Cat: Artifact Integrity Validation
Subcat: Attestation Integrity Violation
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-attest-6

## Impact

An image in the registry has a signature attached, but cryptographic verification fails — the signature does not match the payload (tamper or corrupt blob).
