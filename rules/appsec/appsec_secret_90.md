# Shopify Generic App Token detected in code
RuleID: APPSEC_SECRET_90
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-90

## Impact

The Shopify App Token grants programmatic access to store data (customer lists, sales, products). Exposure is a Critical Risk allowing an attacker to read or modify sensitive store data, leading to a major data breach or e-commerce fraud.

## How to Fix

[shared B0247]
