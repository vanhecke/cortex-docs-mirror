# GitLab Deploy Token was detected in code
RuleID: APPSEC_SECRET_323
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-323

## Impact

The GitLab Deploy Token is typically a scoped credential for CI/CD operations. Exposure is a High Risk granting an attacker read-access to pull proprietary source code or container images from the registry, facilitating IP theft and reconnaissance of internal architecture.

## How to Fix

[shared B0250]
