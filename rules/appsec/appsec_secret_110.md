# Hugging Face token detected in code
RuleID: APPSEC_SECRET_110
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-110

## Impact

The Hugging Face Token grants access to machine learning models and datasets. Exposure allows for unauthorized usage of high-cost services, leading to billing fraud, and potential exfiltration or manipulation of sensitive training/inference data.

## How to Fix

[shared B0247]
