# Image signed by a recently removed trusted public key found
RuleID: APPSEC-ATTEST-9
Sev: CRITICAL
Cat: Artifact Integrity Validation
Subcat: Signing Key & Trust Misconfiguration
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-attest-9

## Impact

An image was signed with a public key that was previously in the Trusted Public Keys list but has since been removed. This typically indicates a key compromise response, employee offboarding, or deprecated build system.
