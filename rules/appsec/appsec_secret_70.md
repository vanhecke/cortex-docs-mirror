# Typeform API Token detected in code
RuleID: APPSEC_SECRET_70
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-70

## Impact

The Typeform API Token grants access to form data, configurations, and responses. Exposure allows an attacker to exfiltrate sensitive respondent information (PII), manipulate form configurations, or misuse tracking capabilities.

## How to Fix

[shared B0247]
