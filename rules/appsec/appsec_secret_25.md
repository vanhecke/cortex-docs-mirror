# Atlassian Oauth2 Key detected in code
RuleID: APPSEC_SECRET_25
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-25

## Impact

The Atlassian OAuth2 Key (Client ID/Secret) enables an attacker to impersonate the user involved in the OAuth flow, granting them read/write access to Jira data (project, issue, user information) based on the user's permissions.

## How to Fix

[shared B0250]
