# Sourcegraph Access Token v1 detected in code
RuleID: APPSEC_SECRET_312
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-312

## Impact

The Sourcegraph Access Token grants unauthenticated programmatic access to your organization's entire codebase, search history, and code insights. Exposure is a Critical Risk that can lead to massive intellectual property theft and aids in reconnaissance to find other hardcoded credentials or vulnerabilities across your entire source code history.

## How to Fix

[shared B0250]
