# Shopify Keys detected in code
RuleID: APPSEC_SECRET_258
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-258

## Impact

The Shopify Keys (PAT/API key) grant programmatic access to a store's data. Exposure is a Critical Risk allowing an attacker to read or modify store data (customer lists, sales reports), leading to a major data breach or e-commerce fraud.

## How to Fix

[shared B0251]
