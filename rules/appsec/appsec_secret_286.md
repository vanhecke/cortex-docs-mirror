# Freshdesk API Token detected in code
RuleID: APPSEC_SECRET_286
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-286

## Impact

The Freshdesk API Token grants access to customer support data. Exposure leads to a data breach of sensitive customer support data (including PII), allowing an attacker to manipulate helpdesk data or engage in customer phishing.

## How to Fix

[shared B0247]
