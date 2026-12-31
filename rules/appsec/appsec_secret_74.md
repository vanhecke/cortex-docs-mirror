# Vercel API Token detected in code
RuleID: APPSEC_SECRET_74
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-74

## Impact

The Vercel Access Token grants access to projects and deployment configurations. Exposure allows unauthorized access to projects, modification of deployment configurations, and potential exposure of environment variables.

## How to Fix

[shared B0251]
