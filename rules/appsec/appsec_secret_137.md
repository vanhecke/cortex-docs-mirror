# Zendesk Token detected in code
RuleID: APPSEC_SECRET_137
Sev: HIGH
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-137

## Impact

The Zendesk Token grants programmatic access to customer support data. Exposure leads to a data breach of sensitive customer data, allowing an attacker to manipulate helpdesk data, delete tickets, or engage in customer phishing campaigns.

## How to Fix

[shared B0247]
