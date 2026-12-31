# Artifactory Access Token detected in code
RuleID: APPSEC_SECRET_321
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-321

## Impact

The Artifactory Access Token authenticates to the JFrog ecosystem. Exposure is a Critical Supply Chain Risk allowing an attacker to overwrite binary artifacts or inject malicious dependencies (e.g., into npm/maven repos), which are then automatically pulled by downstream build pipelines.

## How to Fix

[shared B0250]
