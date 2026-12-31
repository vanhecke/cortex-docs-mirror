# CircleCI pipeline uses an unpinned container image
RuleID: APPSEC_CICD_254
Sev: LOW
Cat: Artifact Integrity Validation
Tags: cortex-cloud; appsec
src: ci-cd-security/artifact-integrity-validation/appsec-cicd-254

## Impact

Docker containers used without digests are mutable, which may cause a security risk. Attackers with access to the container registry could potentially replace the image with a malicious version, introducing malicious code. This code might be executed in the pipeline using this container image to access secrets available in the pipeline, and read or modify the associated repository's source code.
