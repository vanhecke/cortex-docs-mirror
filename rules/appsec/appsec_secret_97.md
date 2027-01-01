# Shopify Private App Token detected in code
RuleID: APPSEC_SECRET_97
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-97

## Impact

The Shopify Private App Token grants programmatic access to store data. Exposure is a Critical Risk allowing an attacker to read or modify sensitive store data (customer lists, sales, products), leading to a major data breach or e-commerce fraud.

## How to Fix

[shared B0247]
