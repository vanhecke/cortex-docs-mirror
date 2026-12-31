# Pingdom Token detected in code
RuleID: APPSEC_SECRET_150
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-150

## Impact

The Pingdom Token grants access to monitoring and reporting data. An attacker could extract sensitive performance metrics, disrupt monitoring schedules, or disable alerts, masking a real service outage.

## How to Fix

[shared B0251]
