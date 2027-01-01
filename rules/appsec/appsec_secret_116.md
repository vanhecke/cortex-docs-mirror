# MongoDB Atlas Keys Secret detected in code
RuleID: APPSEC_SECRET_116
Sev: HIGH
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-116

## Impact

The MongoDB Atlas Keys Secret grants server-to-server access to cloud resources. Exposure allows unauthorized access to databases, potentially leading to data exfiltration, modification, or deletion. This is a Critical Risk causing operational disruption and financial loss.

## How to Fix

[shared B0249]
