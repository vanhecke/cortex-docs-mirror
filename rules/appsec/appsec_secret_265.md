# Figma Personal Access Token detected in code
RuleID: APPSEC_SECRET_265
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-265

## Impact

The Figma Personal Access Token grants programmatic access to a user's account and design projects. Exposure allows an attacker to view, edit, or delete confidential design files and assets, causing disruption and intellectual property theft.

## How to Fix

[shared B0251]
