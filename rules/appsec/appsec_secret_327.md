# Infracost API Key was detected in code
RuleID: APPSEC_SECRET_327
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-327

## Impact

The Infracost API Key connects to cloud cost estimation services. Exposure is a Low Risk primarily affecting your account's query quota, though it could prevent engineers from receiving accurate cost diffs in pull requests, obscuring potential cloud bill spikes.

## How to Fix

[shared B0247]
