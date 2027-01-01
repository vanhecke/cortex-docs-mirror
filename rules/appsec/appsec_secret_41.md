# Fastly Personal Token detected in code
RuleID: APPSEC_SECRET_41
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-41

## Impact

The Fastly Personal Token grants access to Content Delivery Network (CDN) services. Exposure allows an attacker to unauthorizedly modify CDN configurations or purge content, leading to service disruption or content manipulation.

## How to Fix

[shared B0247]
