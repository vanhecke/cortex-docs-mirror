# Cloudera model key detected in code
RuleID: APPSEC_SECRET_209
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-209

## Impact

The Cloudera model key grants access to machine learning models and data lake functions. If exposed, an attacker could gain unauthorized access to sensitive data, or run costly operations, resulting in significant financial losses.

## How to Fix

[shared B0251]
