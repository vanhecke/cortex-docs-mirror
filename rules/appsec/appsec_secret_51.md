# Jira Token detected in code
RuleID: APPSEC_SECRET_51
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-51

## Impact

The Jira Token grants programmatic access to project information. Exposure leads to a breach of sensitive project information, allowing an attacker to manipulate project data and cause operational disruption.

## How to Fix

[shared B0251]
