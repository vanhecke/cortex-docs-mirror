# Google Bard API Key detected in code
RuleID: APPSEC_SECRET_177
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-177

## Impact

The Google Bard API Key authenticates requests to costly and proprietary AI models. Exposure is an Extremely Critical Risk, enabling an attacker to trigger massive consumption and billing fraud, and potentially access or poison enterprise data pipelines connected to the models.

## How to Fix

[shared B0251]
