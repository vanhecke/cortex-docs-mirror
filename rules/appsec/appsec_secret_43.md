# GitHub Token detected in code
RuleID: APPSEC_SECRET_43
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-43

## Impact

A GitHub Token (PAT, OAuth, or App Token) is a primary credential for programmatic access to GitHub resources. Compromise of this token enables an attacker to tamper with version control, steal proprietary code, or use the token to escalate privileges within connected organizational resources.

## How to Fix

[shared B0246]
