# IBM COS HMAC credentials detected in code
RuleID: APPSEC_SECRET_355
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-355

## Impact

The IBM Cloud Object Storage (COS) HMAC credential provides S3-compatible access. Exposure is a Critical Risk allowing an attacker to interact with storage buckets, reading sensitive files, deleting backups, or hosting malware using standard S3 tools.

## How to Fix

[shared B0248]
