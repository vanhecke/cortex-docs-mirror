# MongoDB credentials detected in code
RuleID: APPSEC_SECRET_304
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-304

## Impact

MongoDB Credentials grant an attacker unauthorized access to databases, potentially leading to data exfiltration, modification, or deletion. This causes operational disruptions and financial loss.

## How to Fix

[shared B0249]
