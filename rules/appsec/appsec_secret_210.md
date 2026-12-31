# Akamai API client secret detected in code
RuleID: APPSEC_SECRET_210
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-210

## Impact

The Akamai API Client Secret is the confidential credential granting programmatic access to content delivery and security configuration services. Exposure allows an attacker to impersonate the client and unauthorizedly modify CDN configurations or alter core WAF security policies, leading to service disruption or a bypass of perimeter defenses.

## How to Fix

[shared B0252]
