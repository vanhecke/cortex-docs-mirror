# DigitalOcean Spaces secret detected in code
RuleID: APPSEC_SECRET_251
Sev: MEDIUM
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-251

## Impact

The DigitalOcean Spaces Secret Key is the highly confidential component granting S3-compatible programmatic access to object storage buckets. Exposure is a Critical Risk as it allows unauthorized parties to read, write, or delete data in the associated buckets, resulting in massive data leakage, corruption, or financial loss.

## How to Fix

[shared B0252]
