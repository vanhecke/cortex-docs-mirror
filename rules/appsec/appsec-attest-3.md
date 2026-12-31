# Image signature verification failed due to untrusted public key in pipeline
RuleID: APPSEC-ATTEST-3
Sev: HIGH
Cat: Artifact Integrity Validation
Subcat: Signing Key & Trust Misconfiguration
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-attest-3

## Impact

The cortex-cli attest verify command run in the pipeline (pre-deploy gate) detected an artifact signed by a signing key NOT in the customer's Trusted Public Keys. Deployment should not proceed.
