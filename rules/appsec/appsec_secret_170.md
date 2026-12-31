# Codeclimate key detected in code
RuleID: APPSEC_SECRET_170
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-170

## Impact

The Codeclimate Key grants access to sensitive data about the development process and code quality metrics. Exposure allows an attacker to read sensitive security vulnerability data and manipulate quality gates.

## How to Fix

[shared B0251]
