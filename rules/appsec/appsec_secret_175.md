# Zillow Key detected in code
RuleID: APPSEC_SECRET_175
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-175

## Impact

The Zillow Key grants access to Zillow's API services for real estate data. Exposure can lead to unauthorized API usage (billing fraud) and potential data exfiltration of property details and valuations.

## How to Fix

[shared B0251]
