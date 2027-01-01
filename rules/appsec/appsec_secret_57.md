# PagerDuty Authorization Token detected in code
RuleID: APPSEC_SECRET_57
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-57

## Impact

The PagerDuty Authorization Token grants access to incident management and response data. Exposure allows an attacker to access sensitive incident data, disrupt alerting workflows, or silence critical service alerts, masking outages.

## How to Fix

[shared B0247]
