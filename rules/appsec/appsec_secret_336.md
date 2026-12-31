# Artifactory Reference Token With Host detected in code
RuleID: APPSEC_SECRET_336
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-336

## Impact

The Artifactory Reference Token (With Host) is a specialized token containing the target instance URL. Exposure is a Critical Risk as it provides both the credentials and the exact location of the artifact registry, removing the need for an attacker to perform reconnaissance.

## How to Fix

[shared B0250]
