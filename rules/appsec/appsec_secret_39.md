# Dynatrace token detected in code
RuleID: APPSEC_SECRET_39
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-39

## Impact

The Dynatrace Token grants access to performance and monitoring data. Exposure allows an attacker to read sensitive operational data, extract proprietary performance metrics, or manipulate monitoring settings to mask service issues.

## How to Fix

[shared B0247]
