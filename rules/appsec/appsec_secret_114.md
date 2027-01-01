# Clarifai API Key detected in code
RuleID: APPSEC_SECRET_114
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-114

## Impact

The Clarifai API Key grants access to AI models for image and video recognition. Exposure allows for unauthorized usage of high-cost services, leading to billing fraud, and potential exfiltration or manipulation of sensitive training/inference data.

## How to Fix

[shared B0247]
