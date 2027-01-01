# Tableau Personal Access Token detected in code
RuleID: APPSEC_SECRET_174
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-174

## Impact

The Tableau Personal Access Token (PAT) grants the creator's privileges for REST API access. Exposure allows an attacker to gain an authenticated session, risking exfiltration of sensitive business data and disruption of automation scripts.

## How to Fix

[shared B0247]
