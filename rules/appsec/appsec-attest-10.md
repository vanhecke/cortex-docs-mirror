# Expired signing key found
RuleID: APPSEC-ATTEST-10
Sev: MEDIUM
Cat: Artifact Integrity Validation
Subcat: Signing Key & Trust Misconfiguration
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-attest-10

## Impact

An image was signed with a key whose Trusted Public Keys entry is marked expired. New verifications against this signing key will fail.
