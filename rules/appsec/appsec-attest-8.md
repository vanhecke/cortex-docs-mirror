# Image signed by an untrusted public key found
RuleID: APPSEC-ATTEST-8
Sev: HIGH
Cat: Artifact Integrity Validation
Subcat: Signing Key & Trust Misconfiguration
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-attest-8

## Impact

An image's signature is cryptographically valid, but the signing key (key fingerprint) is NOT in the customer's Trusted Public Keys.
