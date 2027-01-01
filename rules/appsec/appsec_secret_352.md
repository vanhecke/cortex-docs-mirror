# Firecrawl API Key detected in code
RuleID: APPSEC_SECRET_352
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-352

## Impact

The Firecrawl API Key is used for turning websites into LLM-ready data. Exposure is a Medium Risk allowing an attacker to use your credits to scrape massive amounts of data from the web, potentially violating terms of service and incurring costs on your account.

## How to Fix

[shared B0247]
