# GitGuardian Internal Monitoring Key was detected in code
RuleID: APPSEC_SECRET_325
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-325

## Impact

The GitGuardian Internal Monitoring Key protects the security dashboard itself. Exposure is a Medium Risk allowing an attacker to blind your security team by deleting incidents, muting alerts, or whitelisting their own malicious commits to avoid detection.

## How to Fix

[shared B0251]
