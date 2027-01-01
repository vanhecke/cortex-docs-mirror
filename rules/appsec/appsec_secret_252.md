# DigitalOcean Spaces connection string detected in code
RuleID: APPSEC_SECRET_252
Sev: MEDIUM
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-252

## Impact

The DigitalOcean Spaces Connection String contains the full set of credentials (endpoint, Access Key, and Secret Key). Exposure is a Critical Risk as it provides an attacker with all necessary information for immediate, full access (Read/Write/Delete) to object storage buckets, resulting in massive data leakage or corruption.

## How to Fix

[shared B0248]
