# MonkeyLearn API Key detected in code
RuleID: APPSEC_SECRET_113
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-113

## Impact

The MonkeyLearn API Key grants access to machine learning models for text data analysis. Exposure allows for unauthorized usage of high-cost services, leading to billing fraud, and potential exfiltration or manipulation of sensitive training/inference data.

## How to Fix

[shared B0247]
