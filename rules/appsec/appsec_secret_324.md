# GitLab Runner Authentication Token was detected in code
RuleID: APPSEC_SECRET_324
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-324

## Impact

The GitLab Runner Authentication Token connects a build agent to the GitLab instance. Exposure is a High Risk allowing an attacker to register a "rogue runner" that intercepts legitimate build jobs, stealing environment variables and secrets meant for production deployments.

## How to Fix

[shared B0250]
