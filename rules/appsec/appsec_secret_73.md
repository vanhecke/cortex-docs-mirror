# Cloudflare API Credential detected in code
RuleID: APPSEC_SECRET_73
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-73

## Impact

The Cloudflare API Credential grants access to the CDN and security settings. Exposure can lead to exposure of DNS records, modification of security settings, and disruption of web services.

## How to Fix

[shared B0251]
