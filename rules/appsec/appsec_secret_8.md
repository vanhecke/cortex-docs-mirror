# IBM COS HMAC credential detected in code
RuleID: APPSEC_SECRET_8
Sev: LOW
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-8

## Impact

IBM COS HMAC Credentials (Access Key/Secret Key) grant S3-compatible access to IBM Cloud Object Storage. Exposure allows an attacker to upload, download, or delete objects, resulting in data breaches, data corruption, or unauthorized usage charges.

## How to Fix

[shared B0252]
