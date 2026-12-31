# Adobe API Secret detected in code
RuleID: APPSEC_SECRET_148
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-148

## Impact

The Adobe API Secret is a confidential Client Secret. Exposure grants an attacker full, unauthorized control over the associated account or application's resources, including accessing or manipulating content, data, or licensed services.

## How to Fix

[shared B0251]
