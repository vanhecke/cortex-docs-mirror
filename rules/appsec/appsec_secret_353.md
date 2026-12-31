# GitLab Feature Flags Client Token detected in code
RuleID: APPSEC_SECRET_353
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-353

## Impact

The GitLab Feature Flags Client Token grants read-only access to flag configurations. Exposure is a Low-to-Medium Risk allowing an attacker to enumerate hidden features before they are released, aiding in competitive intelligence or finding unreleased attack surfaces.

## How to Fix

[shared B0250]
