# MongoDB Atlas Keys ID detected in code
RuleID: APPSEC_SECRET_117
Sev: LOW
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-117

## Impact

The MongoDB Atlas Keys ID is the public key component. When exposed with the Private Key (Secret), it completes the credential set, granting attackers full, unauthorized control over the database system, enabling catastrophic data breaches.

## How to Fix

[shared B0253]
