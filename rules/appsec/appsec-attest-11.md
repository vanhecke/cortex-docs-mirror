# Key has not been rotated within the required period
RuleID: APPSEC-ATTEST-11
Sev: LOW
Cat: Artifact Integrity Validation
Subcat: Signing Key & Trust Misconfiguration
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-attest-11

## Impact

A public key in Trusted Public Keys has been registered for longer than the customer's configured Key Rotation Reminder Period without being rotated.
