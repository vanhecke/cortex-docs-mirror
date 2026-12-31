# OpenWeatherMap Token detected in code
RuleID: APPSEC_SECRET_124
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-124

## Impact

The OpenWeatherMap Token grants access to global weather data and forecasts. Exposure allows an attacker to make unauthorized requests, leading to billing fraud and unexpected service charges.

## How to Fix

[shared B0251]
