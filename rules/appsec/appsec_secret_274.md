# Atlassian Access Token detected in code
RuleID: APPSEC_SECRET_274
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-274

## Impact

An Atlassian Access Token is a long-lived token used to authenticate programmatic access to Atlassian services like Jira, Confluence, or Bitbucket. A leaked token grants the attacker the ability to impersonate the token owner and access project data, modify issue statuses, or download source code.

## How to Fix

[shared B0246]
