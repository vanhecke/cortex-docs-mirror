# GitLab Token detected in code
RuleID: APPSEC_SECRET_44
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-44

## Impact

A GitLab Token (Personal Access Token) is used for API authentication and Git access via HTTP Basic Auth. A leaked token allows an attacker to impersonate the user, gaining access to private repositories, group assets, and the ability to tamper with the software development lifecycle.

## How to Fix

[shared B0246]
