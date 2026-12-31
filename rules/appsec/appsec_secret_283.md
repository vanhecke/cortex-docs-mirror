# Cloudinary API Key URL detected in code
RuleID: APPSEC_SECRET_283
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-283

## Impact

The Cloudinary API Key grants authenticated access to media management services. Exposure allows an attacker to upload, delete, or manipulate media assets, resulting in unauthorized media injection, content deletion, or bandwidth billing fraud.

## How to Fix

[shared B0251]
