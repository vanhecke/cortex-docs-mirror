# Artifactory Reference Token detected in code
RuleID: APPSEC_SECRET_342
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-342

## Impact

The Artifactory Reference Token is a lightweight token used for authentication. Exposure is a High Risk allowing an attacker to interact with the Artifactory API to pull dependencies or push malicious packages, compromising the integrity of the software supply chain.

## How to Fix

[shared B0250]
