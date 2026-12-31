# Brave Search API Key detected in code
RuleID: APPSEC_SECRET_329
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-329

## Impact

The Brave Search API Key grants programmatic access to Brave's search index. Exposure is a Medium Risk that allows an attacker to exhaust your paid search query limits, causing denial-of-service for features in your application that rely on web search results.

## How to Fix

[shared B0251]
